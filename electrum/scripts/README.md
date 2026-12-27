These are scripts and small utilities developers or power-users might find interesting.

They are standalone, don't depend on each other and nothing depends on them.
Neither the GUI nor the CLI should depend on these in any way.

For a snapshot of server tips, [peers.py](peers.py) prints the server,
height and block hash in order of increasing height. Compare hashes
within a single height. Two servers a block apart can both be following
the same chain. If hashes differ at the same height, check again after
the next block. For a mainnet cross-check, choose a Bitcoin explorer
with block search on [Chain.Love](https://bitcoin.chain.love/toolbox/explorers)
and look up that height rather than the latest block.

To follow one connection over time, [block_headers.py](block_headers.py)
prints a one-element list for each update. The `hex` field contains the
serialized header. Use the hash printed by `peers.py` for a block ID.

The scripts use electrum as a python library, sometimes as a goal in itself, to showcase how to script something.
