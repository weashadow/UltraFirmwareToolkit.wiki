Thanks to the help of [this link](https://github.com/nviennot/reversing-mono4k/blob/main/writeup/part10/README.md), one can construct extracted `exposure_test_image0.bin` `exposure_test_image1.bin` `exposure_test_image2.bin` by this way:
```js
const Jimp = require('jimp');
const fs = require('fs');

async function decodeCtbImage(encodedRle) {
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
        let decoded = await decodeCtbImage(data);
        decoded.write('./exposure_test_image1.png');
    }
});
```

The gray scale still need to be adjusted.

The next step is show the image on Saturn 3 Ultra by command. Sit tight.