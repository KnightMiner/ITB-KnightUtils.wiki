## Image Bit Depth Too Low

Either the modloader or Into the Breach itself supports a minimum bit depth of 8 in PNG images. Some PNG editors, such as Paint.NET, support saving with 4-bit depth, and will automatically select that depth if possible. This causes an image to load just fine with `modApi:appendAsset()` and to appear fully invalid, while still showing as missing in game.

### Verify

To verify this is the problem, right click on the image and click "properties". Under the "Details" tab, you should see "Bit depth".

### Fixing

If using Paint.NET, simply click "Save As", and when the image settings box pops up, manually select 8-bit depth instead of leaving it on auto.