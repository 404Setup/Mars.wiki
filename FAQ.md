## Why not use net/http instead of fasthttp?
Well, first I've tried it in gin and it got a really bad performance.

Fasthttp has very high performance, of course, it does this by trading memory for CPU, but net/http doesn't seem to help at all, and is actually worse.

After I replaced fasthttp with gin, turned off active GC, and then uploaded to vine-server, the memory usage of gin was twice that of fasthttp (when active GC was also turned off for fasthttp). Oh no....

Since I didn't have git setup, I wasted an hour of my life testing it and then slowly rolling it back. So now Mars is still based on fasthttp.

## Can I use TLS on Mars?
It is not recommended to do this. Although I added TLS support in 1.3.0, it is still experimental. You should close the public access of the Mars port in the firewall, and then use software such as caddy, nginx to proxy its traffic.

## How much memory should Mars occupy?
I will upload two jars, bundler and paperclip, at the same time. They occupy 143M on the hard disk. After passing Mars, Mars occupies 123M of memory. If `active_gc` is enabled, the memory is recycled to 57M after the upload is completed. If `all_recycled` is enabled, it is 7M.