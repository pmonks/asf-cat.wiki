**Q.** What is this?  
**A.** The [Apache Software Foundation](https://www.apache.org/) openly publishes [their 3rd party license policy](https://www.apache.org/legal/resolved.html) for open source projects that they host.  That policy provides those projects with legal guidance on whether the license(s) used by 3rd party code that the project contains, distributes, or depends upon are compatible with the Apache license.  This library attempts to provide that policy in an executable form (i.e. as a Clojure library).

**Q.** Why is this relevant to me?  
**A.** If you're distributing your project under the Apache license, the ASF's policy is amongst the best possible _free_ legal advice you'll find concerning license compatibility with any 3rd party code that your project contains, distributes, or depends upon.  It's useful to be able to automate the checking of that policy e.g. [from your build script](https://github.com/pmonks/tools-licenses).

**Q.** But I don't intend to host my project with the Apache Software Foundation?  
**A.** Even so you should still be carefully considering whether the restrictions (if any) that the licenses of 3rd party software that you include, distribute, or depend upon from your project are appropriate or not, since those restrictions may place onerous burdens on you and/or the users of your project and/or be in conflict with the Apache license.  The ASF's policy can help with that due diligence, as it was constructed and is maintained by some of the most experienced Open Source legal folks in the industry.

**Q.** My project isn't Apache licensed, is this library relevant?  
**A.** No.
