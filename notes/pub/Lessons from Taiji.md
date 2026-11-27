https://tianyin.github.io/pub/taiji.pdf

This is Facebook's edge load balancer. It's trying to solve the same problem as Thalamus. Let's see what's interesting and/or useful.

Taiji is a load balancer on top of a fundamentally different product to Thalamus. While both are load balancers, the job of an effective load balancer is unfortunately to leakily abstract the underlying services. All this to say - Facebook is balancing across CPU services. In the words of my esteemed colleague Yaseen Hamdullay, CPU is an elastic resource. GPU is not.
#### Cache Locality is ~~king~~ very important

I think this is a problem at very big scale, more so than a problem to be solved at Cerebrium's scale. However hitting the same caches is surprisingly important, consider the $ cost of distributing cache to multiple data centers. Most caches will be read-through. Proactively distributing the caches everywhere is possible but incredibly expensive (both for egress costs, as well as storage).
Caches in Cerebrium world are usually very big - registry, persistent storage blobs, etc - we doesn't (and shouldn't!) know our user workloads well enough to cache at a lower level. So distributing these before they're needed can be crippling.

This is mostly interesting because it's an argument against widely distributing a user's workloads. Naively, a router wants to minimise latency and the more endpoints it can choose from, the more accurate a decision it can presumably make. More horizontal is also more robust. There are many arguments in favour of wide distribution, this is one of the few counter-pressures. We must remember that routing is a scale signal (and in fact, the *only* signal if the user is not running any workloads at the time of request) for a user workload, so we unfortunately need to consider scaling concerns.

#### Consider strongly what signals are unique and cacheable

The main thesis of Taiji is that user interconnectedness is a useful data point. A very cool thing it's doing is biasing routing for connected (friended, following, whatever) users to the same data centers! Users connected to each other are more likely to be exposed to similar content, so if they're served by the same data centers, they gain access to the same caches. Their paper claimed up to 17% reduction in data fetches (cache misses).

I'm not sure yet what analogs exist at Cerebrium - maybe there are none - but for me this was one of those moments where you feel your mind being opened. Lovely.

#### It's weighted random all the way down

I was very surprised to find that at its heart Taiji is weighted random. Their "Runtime" generates a routing table, which is essentially pre-solved routing weights like:
```
{
  clusterA: 90%,
  clusterB: 10%
}
```
And then their "Pipeline" is responsible for the actual request processing - reading a weight from a table and generating a random number.

It's relieving to find out the decisions I made are backed up by published papers by people far smarter than me. Thalamus is obviously far less sophisticated than established, battle-proven solutions like Taiji, but at the very least it feels like in the solution space thalamus belongs on a similar vector.

![[Pasted image 20260923124442.png]]
*in the same general direction. slight error is on purpose and meaningful, **not** a mouse accuracy concern*

#### Separate the solver and the pipeline

Taiji distinguishes between the "Runtime" and the "Pipeline." Precomputing a routing decision and simply applying it to requests is something that I have known thalamus would need to do as scale increases, but I did not consider that it could be two completely distinct services communicating across this very simple routing table. Beautiful.

This distinction is nice for a number of reasons:
- Speed, the Pipeline is handling real user traffic. Milliseconds are at a premium, especially when you're pushing millions of requests per who knows how short Facebook are doing so.
	- CPU cycles are a shareable but limited resource that is prone to starvation.
- Separation of concerns. If you want smart routing, it pays to not have things like connection management and/or proxy behaviour polluting the codebase.
	- Maybe this is changing with agent-driven coding, untidy codebases appear to carry far less technical debt than before, however my expectation is that good code architecture will pay itself back in saved tokens.
- Separation of scale. The Pipeline is something that is horizontally scalable. The Runtime is not. Only one thing needs to (and should) be making routing decisions at one time, servers handling traffic must scale according to demand.

#### Facebook solutions are not the right ones for me

Taiji works in part because it's smart, but in part because of the solution space. The paper ambiguously calls it connection-aware routing which is annoying - "connection" is a loaded term here - but they mean user interconnectedness. So that's one thing that doesn't apply. But the more important thing that is that Facebook routing is designed for the kind of scale where the laws of averages start to apply. The workloads that Thalamus is trying to handle are also far different to what Facebook was solving.

This can be seen in how slow their solver works. According to them, each solve takes on the order of seconds (2.81s to be exact). If they 4x their capacity, that goes up to 43.97s! It sounds shocking, but in the real world when you are operating at this scale, traffic likely becomes fairly predictable. Or at least grows and shrinks linearly. If your traffic spikes 10-20x over the course of about 5 seconds, which we do see, a 44s solver isn't useful.

#### The right abstractions

One excellent decision that was made in Thalamus was composability. Taiji is doing the same thing, taken a step further. It appears they are abstracting a 'reader' concept which I assume produces a structured type that the 'solver' processes. Thalamus does this, kind of, it's a small thing that has incredibly useful side-effects:
- New inputs typically plug in to existing solvers quickly and seamlessly (without touching the dangerous decision code).
- Simulations are very easy. Since you can inject a local-only 'reader', you can run the production 'solver' against it. This allows you to make small changes to the solver, and test them on either a stable, known dataset (that produces known results), or on replicated live traffic.
- It's pretty. Good separation sets up logical boundaries, and in the agentic era this likely saves tokens and keeps our sessions smarter.

##### Traffic pipeline is hard

I gotta say things get quite murky at some point, around when they start talking about the Traffic pipeline (which is the piece that actually utilises the routing table). It seems like there isn't quite such a clean separation between the 'decision' layer and the 'transport' layer as I had initially thought. I got quite confused from here on out and I think this is a place I need to strengthen my skillset.

##### Catching bugs

Something I don't do enough is actually take note of the 'shape' of bugs that happen. The Taiji paper speaks often and wisely about these experiences. For example:
- the most insidious bugs they have are not things like connections timing out or 'fail-stop' (sic) type bugs. It's more semantic routing errors. We have this too - routing based on too-stale data, weighing cost vs latency wrong, etc etc.
- input validation bug has already happened. Taiji mentions this in passing as something they do, but I suspect somewhere, sometime, they had a validation error similar to the one where we did not verify domains.
If there are lots of these similar errors we need to respond. We won't know if we don't keep track.