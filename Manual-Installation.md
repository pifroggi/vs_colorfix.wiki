## 1. Install vs_colorfix

Download and put the entire `vs_colorfix` folder into your vapoursynth scripts folder, or your python site-packages folder.

You can also use pip for this and only do manual dependency installation: `pip install -U vs_colorfix --no-deps`

<br />

## 2. Install Dependencies

* [vsncnn (for NCNN), vsort (for DirectML), vstrt (for TensorRT)](https://github.com/AmusementClub/vs-mlrt) *(optional GPU backends for Wavelet and Guided Color Fix)*
* [vsov](https://github.com/AmusementClub/vs-mlrt) *(optional CPU backend for Guided Color Fix)*
* [atwt](https://github.com/yuygfgg/Vapoursynth-ATWT) *(optional CPU backend for Wavelet Color Fix)*
* [vszip](https://github.com/dnjulek/vapoursynth-zip) *(optional speed boost for Average Color Fix)*

> [!TIP]
> You only need to install the backends you intend to use. Check the backend parameter docs and benchmarks for more information.
