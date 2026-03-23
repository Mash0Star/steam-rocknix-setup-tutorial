# How to build a runimage with Steam for ROCKNIX

# Requirements
an ARM64 host (Arch Linux ARM is what i used)
runimage (aarch64): https://github.com/VHSgunzo/runimage
FEX-Emu (compile it yourself): https://github.com/FEX-Emu/FEX
Steam Bootstrap (get it from any Steam install on Linux or from the deb package)

# Setup
* Step 0: compile FEX-Emu
* Step 1: put the runimage-aarch64 into a folder, this will make it easier to get to the rootfs
* Step 2: open your Terminal inside of the folder and run ``su`` to become root (we need this because ROCKNIX is root only)
* Step 3: start the runimage with ``RIM_OVERFS_ID="steam" RIM_KEEP_OVERFS=1 RIM_UNSHARE_HOME=1 RIM_ALLOW_ROOT=1 ./runimage-aarch64``
* Step 4: open the fodler in a secondary Terminal running root (with ``su``) and make this folder``overlayfs/steam/layers/rootfs/.local/share/Steam/`` then copy over your steam bootstrap files ``cp -r /home/{YOURUSERNAMEHERE}/.local/share/Steam/bootstrap.tar.xz overlayfs/steam/layers/rootfs/.local/share/Steam/`` then change directory into the folder ``cd overlayfs/steam/layers/rootfs/.local/share/Steam/`` extract it ``tar -xf bootstrap.tar.xz``.
# Sanity Check!
okay, check on Terminal 2 if you did it correctly ``ls -la``, it should show the steam.sh alongside the other bootstrap files.
* Step 5: copy over the FEX-Emu files you've compiled and installed, this will depend on what distro you use, but for Arch Linux, do this in a newly opened termnial 3 (no root this time) ``cd overlayfs/steam/layers/rootfs/`` ``sudo mkdir usr`` ``sudo mkdir usr/bin/`` ``sudo mkdir usr/lib`` ``sudo mkdir usr/share`` ``cd usr/bin/`` ``sudo cp -r /usr/bin/FEX /usr/bin/FEXBash /usr/bin/FEXConfig /usr/bin/FEXGetConfig /usr/bin/FEXInterpreter /usr/bin/FEXOfflineCompiler /usr/bin/FEXpidof /usr/bin/FEXRootFSFetcher /usr/bin/FEXServer .`` ``cd ../lib/`` ``sudo cp -r /usr/lib/fex-emu /usr/lib/libFEXCore.so /usr/lib/libxxhash.so* /usr/lib/libfmt.so* .`` ``cd ../share/`` ``sudo cp -r /usr/share/fex-emu .``
* Step 6: go to Terminal 1 and download the Fedora 40 (yes Fedora 40) ROOTFS with ``FEXRootFSFetcher`` and make sure to extract it and set it as default.
* Step 7: Remove the old sqaushfs to save space ``cd ~/.local/share/fex-emu/RootFS/`` and then delete the file ``rm Fedora_40.sqfs``.
* Step 8: build the runimage! you can re-open Terminal 2 in the same folder as the runimage-aarch64, then compile it! ``RIM_ALLOW_ROOT=1 RIM_OVERFS_ID="steam" ./runimage-aarch64 rim-build``.

# And you are done! :D
sorry if the tutorial sucks, feel free to improve it or whatever.
