Siri API works like GoogolPlex, and it might seem strange, but I had the same idea when I started to use Siri a few days ago. So GoogolPlex was just a bit faster than me ;(.  
But I wanted to tell you how it works right?  

I'm using Squid Proxy for HTTPS interception. Instead of trying to hack Siri, I just track the requested Google search URL's and wait until theay start with the defined keyword (by default Siri). If they are start with the keyword, they are redirected to Siri API were they can be computed with your own rules.

With the pac proxy rule, which you add to your proxy settings, only traffic starting with your keyword will be read by Squid Proxy. So you keep the maximum performance.