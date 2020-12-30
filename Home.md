# Hello, and welcome 
These are notes on my personal (just for fun) experiments and prototypes developed using OpenData and APIs from the UK Parliament site.

I've started by building a new '[Know Your Member (KYM) ](https://stevepeters.github.io/parlicomm/)' prototype. 

I'm not trying here to compete with other excellent tools that help us explore and understand the work of our UK Parliament.  For example,  [TheyWorkForYou.com](https://www.theyworkforyou.com/) does a brilliant job helping the lay person to find out about Parliament's work of and people.  Look at my scripts, and you'll quickly see they aren't especially elegant, don't employ the latest methods techniques (i'm still learning!) and certainly wouldn't pass the production-ready/standards and best practices compliance sniff tests. 
As sort of armchair enthusiast, I'd liken my code to my waistline: bloated but functional. My real motivation is instead to help me:
* better understand how others have developed, documented and published good quality open APIs to serve timely reliable data.  
* as a democracy and open data fan, see what I could do to build some (hopefully) useful insights from these rich resources.

## KYM design and data sources

My main idea for the KYM prototype was to pull together - on a single page - multiple facts about individual members of the house of commons, and house of lords. You'll see I've focussed on understanding:
* the individual's registered interests
* does the individual currently sit on any Commons or Lords Committees?
* What questions has the person asked (in writing, and orally) in the Commons or Lords?
* The individual's current or previous Government, Opposition and Parliamentary roles

To get there, I needed to figure out how to discover and interact with the various APIs serving the underlying data, and technical challenges around blending and combining this information into useful intelligence.
  




