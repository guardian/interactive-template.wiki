Collection of solutions to problems that have been encountered when building interactives on the Guardian.

## ISSUE: Image, video, audio not loading but no error?
Browsers have a maximum number of concurrent connections they can make to the same domain. The number varies from browser to browser but it is usually six open connections. You can see this in the network tab as status "pending". Try running `window.stop()` which kills all connections then viewing the assets again, it should load.

### Solution
* Adding `preload="none"` to `<audio>` and `<video>` elements prevents connections from being left hanging.
* Another solution is serving the content of a different domains, we have interactive.guim.co.uk and visuals.guim.co.uk. Sub-domains also work, that's how YouTube does it https://r3---sn-5hn7ym7e.googlevideo.com/


## ISSUE: Touch or tap event order not triggering as expected
One possible reason could be fastclick. [fastlick][gu-fastlick] is added by the main Guardian JS and tries to remove the 300ms delay that some devices (iOS) have by hijacking the event and then replaying them, this can lead to unexpected results. Fastclick performs user-agent detection to determine if it should be applied, this could explain inconsistency of bugs in Android and iOS. 

[gu-fastlick]:https://github.com/guardian/frontend/blob/master/static/src/javascripts/components/fastclick/fastclick.js

### Solution 
Fastclick can be disable on elements by adding `class="needsclick"`. 