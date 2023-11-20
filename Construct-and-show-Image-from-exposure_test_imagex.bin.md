## Construct image
With the assistant of  [this link](https://github.com/nviennot/reversing-mono4k/blob/main/writeup/part10/README.md), one can construct extracted `exposure_test_image0.bin` `exposure_test_image1.bin` `exposure_test_image2.bin` in this manner:
```js
const Jimp = require('jimp');
const fs = require('fs');

async function constructImage(encodedRle) {
    const width = 11520;
    const height = 5120;
    let image = new Jimp(width, height);

    let x = 0, y = 0;
    let lastColor = 0;

    for (let byte of encodedRle) {
        // Check the high bit
        if (byte & 0x80) {
            // Draw a pixel of shade corresponding to the remaining 7 bits.
            lastColor = Jimp.rgbaToInt(byte & 0x7F, byte & 0x7F, byte & 0x7F, 255);
            image.setPixelColor(lastColor, x, y);
            x++;
        } else {
            // Repeat the previously drawn color pixel n times.
            for (let i = 0; i < byte; i++) {
                image.setPixelColor(lastColor, x, y);
                x++;
                if (x >= width) {
                    x = 0;
                    y++;
                }
            }
        }

        // Move to the next line if necessary
        if (x >= width) {
            x = 0;
            y++;
        }
    }

    return image;
}

fs.readFile('./exposure_test_image0.bin', async (err, data) => {
    if (err) {
        console.error(`Error reading file: ${err}`);
    } else {
        // get ride of the first 48 bytes
        data = data.subarray(0x30);
        let decoded = await constructImage(data);
        decoded.write('./exposure_test_image1.png');
    }
});
```

The gray scale still needs to be adjusted.

## Show image on 12k screen

Before sending image data to the FPGA via SPI, the FPGA command mode should be disabled. Then, a sequence of instructions should be sent:

```
let command = [0, 0xfe];
send(command);  // The actual command been sent should be reversed due to big/little endian.
let command = [0x10, 0xfe];
send(command);
let command = [0x20, 0xfe];
send(command);
let command = [0xfd, 0xfe];
send(command);
```

After that, image data can be sent to the FPGA. However, the bit order should not be reversed. Then, [0x8, 0xfe] should be sent to the FPGA. At this point, the image should be visible on the 12K screen.

