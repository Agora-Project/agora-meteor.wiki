agora client - setup and update

algorithms often require a complete data-set up-front, but are very fast or have optimal results. these are in contrast to incremental algorithms, which are most efficient when slightly altering a data-set.

in order to take advantage of both kinds of algorithms (up-front and incremental), the agora client should work in two stages: setup and update. the two systems which will make use of these stages are the renderer--which displays the post graph; and the partitioner--which determines which posts are visible and should be expanded.

for the renderer, setup means constructing vertex/index arrays to be uploaded to the GPU all at once. this is very efficient because we know the size of the arrays ahead of time, and can upload each array with a single API call.

during setup, the partitioner will construct a balanced k-d tree. balanced k-d trees are extremely fast for spatial queries, but require the entire data-set up front in order to guarantee maximum performance.

upon update, nodes and edges are added/removed one at a time. for the renderer, this means editing the GPU vertex arrays in-place, via the glBufferSubData function. this is the fastest way to make small changes to data in OpenGL. for the partitioner, an update means inserting or removing nodes from its k-d tree. this is the fastest way to dynamically update the tree, but will eventually result in an unbalanced tree.

implemented correctly, this setup/update model will have the client loading quickly and running smoothly.
