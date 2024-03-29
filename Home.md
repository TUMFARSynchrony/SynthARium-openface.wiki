Welcome to the experimental-hub-openface wiki! 🥳

This repository is a fork from the original OpenFace implementation. This fork is created in order to adapt and optimize the OpenFace implementation for experimental-hub.

In order to run the OpenFace and enable it to communicate with the experimental-hub backend, ZeroMQ is leveraged. PAIR-PAIR messaging pattern is used for faster communication.

The following optimizations are implemented for the Action Unit extraction module:
- `refine_hierarchical` is set to False as detailed eye landmarks are not required for the AUs in interest.
- Landmark detection is performed based on the video stream to enable face tracking instead of face detection at each frame.
- Early model loading and warm-up runs are implemented to overcome cold-start problem as the original implementation loads the models when the first frame arrives.
- ROI approach along with a recovery algorithm is implemented to mitigate long encoding/decoding times. Only the ROI image containing the face with some offset is sent to this OpenFace fork from the experimental-hub backend. This results in lower encoding/decoding times as encoding/decoding times are bound to the frame size. The recovery algorithm is responsible for recovering the full frame when the AU extraction fails.

For a better performance, run it with `OMP_NUM_THREADS=1` and `VECLIB_MAXIMUM_THREADS=1` in the environment variables as also suggested [here](https://github.com/TadasBaltrusaitis/OpenFace/wiki/Mac-installation#openblas-performance).
