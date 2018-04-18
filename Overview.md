## Proposal

Transparency (and ethics) should be integrated into the AI architecture design process as a "best practice". People should architect it early on, instead of as an afterthought when the client rejects their solution. Transparency doesn't just affect academics, but can impact adoption of systems by the public sector and large private sector industries that have a big liability/accountability risk (like finance, insurance, health, pharmaceutical, etc).

* Needs to be an integral part of the design from the beginning
* We should propose a "best practices" approach (like Agile)

There are already "recipes" for what model/layer/activation/loss function to use. A recipe needs to also include:
* a data output format + visualization recommendations for "verification"  (not just accuracy vs loss)

Where the data show (generally, but we need more use cases):
* parameter influence on weights in the final prediction (eg, graph/network visualizations)
* layer transformation (eg image heatmaps per epoch)

## Format

### what's the book about?
### who is our reader?
### why do they care?
### what's the market?

## Finding Collaborators

While I'm happy to own the proposal, I see my role more as a facilitator/content integrator (generating content where appropriate). My contribution is the story telling, making it relevant/approachable to the target audience -- I need collaborators with more domain-specific expertise.

* VTT (EU commission had great use cases) 
* contacts as a result of me presenting on this topic at meetups and conferences
* R community sub-groups in Pharma and Finance - They have their own R conferences; R consortium is seeking to get these groups more engaged and wants Marketing Committee members to attend these conferences
* Stanford/WiDS contacts
* R Consortium Proposal, to form a working group
* Anyone else people recommend

## Current Voices

I was asked if there was anyone who was seen as a prominent community champion for this and I said I did not think there was. I would love for there to be several if someone asks me that question in a year ;)

Only voices I've seen are big corp and don't say "how".

* No current grass roots approach/voice
* Instructional materials do provide some methods - but don't explicitly connect to transparency

For example:

* David Kenny's letter to congress - https://www.ibm.com/blogs/policy/kenny-artificial-intelligence-letter/
* AI Now's recommendations - https://medium.com/@AINowInstitute/the-10-top-recommendations-for-the-ai-field-in-2017-b3253624a7
* 2017 AI Now Institute symposium - https://ainowinstitute.org/events/2017-symposium.html
* Ethics and Governance of Artificial Intelligence Fund - https://knightfoundation.org/aifund-faq

## Content Ideas

*     How to visualize your machine/deep learnings in R
*     Problem: visualization methods are scattered/buried across many academic papers
*     Solution: combine them into one resource - also build on existing R stats visualization material
*     Cookbook style
*     Recipes == industry use cases

## Next Steps

* develop patterns/tutorial/presentation content that show ^^
* get reviews from experts on ^^ - get them to develop better ones
* gather use cases from industries most impacted by transparency/ethics concerns
* develop a grass-roots "elevator pitch"/abstract/call to action (use manning proposal to drive this)
* seek out community engagement/co-conspirators (R consortium WG, Linux Foundation WG - eg, a11y, CHAOSS)

## Additional Reading

* https://medium.com/@eirinimalliaraki/toward-ethical-transparent-and-fair-ai-ml-a-critical-reading-list-d950e70a70ea
    * Note that author is a "top AI writer" on Medium but she doesn't have a laundry list of credentials or megacorp affiliation
    * she is currently a student, also co-founded a startup - https://www.linkedin.com/in/eirinimalliaraki/
    * "top AI writer" status can be achieved by anyone (good goal to work towards)
* Sources I've been collecting on the topic since late 2017 - https://github.com/allegory-of-the-ai/brainstorming/wiki/Transparent-Models
* THIS -> Anchors: High-Precision Model-Agnostic Explanations https://homes.cs.washington.edu/~marcotcr/aaai18.pdf
* (via Jim S.) - "Ben Kuipers work is the best I know - trust is the key concept. Trust is key in service science and in opentech AI. We trust what we can model, understand, and predict to "some degree" - and that does not harm us, but provides a service to us in some way." 
  * https://cacm.acm.org/magazines/2018/3/225480-how-can-we-trust-a-robot/fulltext
* (via Jim S.) See institutional trust as just one of many examples, of trust:
  * https://en.wikipedia.org/wiki/Institutional_trust_(social_sciences) Hurley, R.F., Gillespie, N., Ferrin, D.F. & Dietz, G. (2013). Designing Trustworthy organizations. Sloan Management Review 54(4): 75-82.
* (via Jim S.) One of the best books on trust highlights the transparency aspect: https://www.amazon.com/Naked-Corporation-Transparency-Revolutionize-Business/dp/0743246519


