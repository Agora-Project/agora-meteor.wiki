(These are some rough notes regarding my plans for the new WebGL view)

-CLIENT POST SUBSCRIPTIONS-

posts will have to be loaded at incrementally more detailed levels to allow the
user to read posts by simply zooming in, and see the entire forum by zooming out.

*abstract (the minimum level)
*summary (loaded when zoomed in, shows only title and basic post information.)
*full (loaded when further zoomed in, shows entire post.)

the abstract subscription probably returns the entire forum, or the last N
posts, or something.

-CLIENT MEMORY USAGE-

the client needs to know every node and link in the entire forum ahead of time, and store positions for them all one way or another in order to render the overview.

probably spec for most recent 10,000 to 100,000 posts. should be user configurable. here's a breakdown of the data that needs to be stored for an unloaded post:

ID: 17 alphanumeric characters, 62 possible values each
uncompressed, 16 bits per character. (34 bytes)
compressed, 6 bits per character. (12.75 bytes)

Position: 32 bit 2D vector (8 bytes)

Links: im guessing ~5 links per post on average, each an ID.
170 bytes uncompressed, 63.75 compressed

so that's between 84.5 and 212 bytes per unloaded post.
for 10,000 posts that's up to 2.12 megabytes, for 100,000 that's 21.2 megabytes.

this is an acceptable amount of data to frontload, given that it's user configurable and probably defaults to a lower number. Also, these posts should be transmitted once and then stored on the clientside somehow. I believe Meteor does this automatically, but it's hard to be sure.

clienside storage seems to be limited (using IndexedDB or a similar api) to around 50 megabytes on most desktop systems, and 5 megabytes on mobile. That's an upper bound of ~350,000 posts on desktops and ~35,000 for mobiles, and assumes efficient storage.

-CLIENT PERFORMANCE-

The first time a user visits the forum, their computer will need to sort tens of thousands of posts using some form of layered grapher. That, or the server does this occasionally to create a default layout, which is served along with IDs and links.

Either way there are some interesting problems to solve: How often should the server refresh its default layout? Assuming we implement both an incremental and a 'from-scratch' grapher, we will have to choose how often to reset the default graph layout on the server. The client may choose to reset their layout at any time, which simply queries the default positions from the server.

Either way, both grapher algorithms must be fast enough to run on client hardware in a reasonable time, even on large datasets--tens of thousands of posts.
