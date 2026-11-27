
#### Two Random
From Marc Brooker's blog: https://brooker.co.za/blog/2012/01/17/two-random.html

I don't know if this is really going to help us too much right *now*. Our biggest problem is Tavus, and they are currently spread over two servers. Effectively, we are kind of doing two-random currently anyway (although weighted towards headroom), so we should be getting good results. The surprising thing here is it seems like three-random is quite a lot worse than two-random (I guess ultimately if there are `m` backends, choosing `n`-random approaches complete random as `n approaches m).

EDIT: It turns out I misread what two-random is actually. It's choosing two bins from a set of n (> 2) bins at random. Then between those two bins, choose the emptiest and place the load there. I think this kind of works because the emptiest bin will be chosen disproportionately often. That sounds ideologically similar to our current capacity-based weighted random. Maybe 2-rand is no good for us.

#### Lessons from Two Random
Two-random assumes that there are many servers, and you choose (from a queried-and-cached load stat) the two least busy, and randomly pick between the two. The fresher your cache the more effective this is. I think it's because you're reactive to change, and the third-most free server gets swapped in pretty soon.

However, the important thing here is that the origin server is able to tell our LB how busy it is. This is really trivial in theory - an API for asking what is your current capacity is very easy to implement on knative. The hard part is the architecture, getting every LB to connect to every origin server and being chatty is a lot of load and complexity. Our centralisation over Turso is useful for this - turns the network topology from a mesh into a star, and importantly keeps the amount of work activator needs to do to a minimum.

And when I say Activator I think I mean cluster aggregator, it's the canonical 'report data about my cluster' place. (see [[Propagating User Pod State From Activator]])

Anyway, what's both encouraging and discouraging here is that we're kind of converging on the current solution! Except with a couple of nuances that I believe makes this superior.
- asking activator what the load right now is, is easy and it is also extremely precise. No waiting around for a pod to become ready/not ready, and for k8s informers to update.
	- I think this would be the primary benefit
- we should change the thalamus paradigm to no longer use an embedded Turso version. Instead it should do synchronous requests.
	- so now we can tune very precisely the staleness of data in Thalamus. One read per thalamus instance every five seconds isn't terrible. Although it does scan an entire table.
	- cluster_capacities can be scanned a lot less. app_caps is where frequent updates makes a big difference.

#### Gratefulness to my past self
Designing thalamus (and cross cluster scaler) to allow for extremely easy experimentation makes stuff like this so easy. It's not going to be perfect, because I believe currently thalamus expects the same input data to be passed into experimental strategies, but even so. The decision pipeline is super composable and I think that was a brilliant decision, that was made because I knew I wasn't smart enough to come up with the best strategy off the bat.

#### Something important to consider
This is more about scaling. But has a really useful simplification in routing! So, imagine we have two clusters `aws` and `nebius`. XCS splits min 2/2 between the two because reasons. However, user demand is for ~20 apps, which in the most efficient case means the aws/nebius split goes to 10/10. Then cost changes, and it's better to move to Nebius, XCS sets split to 0/4.
However because both clusters are running well in excess of the cost-based split, we continue sending 50% traffic to both, and the XCS cost decision is ignored, both clusters remain at 10/10 actual running instance split.

A solution here is to use the XCS decision as an input to thalamus routing. Bias the traffic a bit, and over time the cheaper cluster gets more and more scale until it's running all the instances (hopefully). It's pretty simple, and also means that Thalamus can mostly ignore cost as a routing bias.

On second thoughts, we can only ignore cost as a routing bias if min/buffer are nonzero, so XCS can actually make a scaling decision that thalamus can use to route. If XCS were to actually distribute `desired` replicas not min/buffer, then we could remove cost from thalamus completely, alas that is not the case and will not be the case until we get rid of knative.

On third thoughts, I don't know if that's a good enough reason not to at least try do it. A nice side-effect is that a scaling_only killswitch would cause a stronger shift in traffic. But on fourth thoughts, a min moving is pretty much instantaneous, meanwhile capacity takes a long time to spin up, could we be incurring some queueing like this? Oh well, I still think it's worth doing.

#### On convincing people
If we need to convince people that the above is useful, we should track planned monthly cost (XCS's decision) vs realised monthly cost (actual $). If the difference between the two is significant, it's very strong evidence that the work is useful. However, I think it may be difficult to accurately track the realised cost per-app. Maybe though, we don't need to track per app. We can just track totals, not per app, and just make sweeping claims about the system as a whole.