# Histogram Equalization

Reference: https://docs.opencv.org/3.1.0/d5/daf/tutorial_py_histogram_equalization.html

Histogram Equalization can be quite interesting when light conditions change as between morning and afternoon. For even better efficiency, "horizon" should probably be clipped from the image so the transformation won't be influenced by changing light on the horizon.

This transformation applies on a grayscale image or on Y component for color images. Following example applies on grayscale images.

The preferred solution would be to implement a specific part for image enhancement (or plug into cv.py part). However I preferred to modifiy camera.py for PiCamera class:

- Add preprocess function

```
    def preprocess(self, array):
        img = cv2.cvtColor(array, cv2.COLOR_BGR2GRAY)
        clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8,8))
        img = clahe.apply(img)
        return cv2.cvtColor(img, cv2.COLOR_GRAY2BGR)
```

We transform the image array to grayscale, apply transformation then back to BGR. The final image actually is grayscale even though the structure is BGR. This is to avoid extensive modifications on model training algorithm.

- Call preprocess right after image acquisition:

```
    def run(self):
        f = next(self.stream)
        frame = self.preprocess(f.array)
        self.rawCapture.truncate(0)
        return frame

    def update(self):
        # keep looping infinitely until the thread is stopped
        for f in self.stream:
            # grab the frame from the stream and clear the stream in
            # preparation for the next frame
            self.frame = self.preprocess(f.array)
            self.rawCapture.truncate(0)

            # if the thread indicator variable is set, stop the thread
            if not self.on:
                break
```
