# Klarity Models

Core ML (FP16) upscaling models for the [Klarity](https://github.com/) iOS app.

Each model is a `.mlpackage` zipped for distribution. The Klarity app downloads
them on demand based on the user's selection in the Model Manager screen.

## Models in v1

| File | Architecture | License | Source |
|---|---|---|---|
| KlarityPhotoFast.mlpackage.zip | SRVGGNet (Compact) | BSD-3 | realesr-general-x4v3 |
| KlarityPhotoBalance.mlpackage.zip | SRVGGNet (Compact) | BSD-3 | realesr-general-wdn-x4v3 |
| KlarityPhotoNet.mlpackage.zip | RRDB | BSD-3 | RealESRNet_x4plus |
| KlarityPhotoWeb.mlpackage.zip | RRDB | CC-BY 4.0 | 4xNomosWebPhoto_esrgan (Phhofm) |
| KlarityPhotoSharp.mlpackage.zip | RRDB | CC-BY 4.0 | 4xNomos2_otf_esrgan (Phhofm) |
| KlarityAnimeVideo.mlpackage.zip | SRVGGNet (Compact) | BSD-3 | realesr-animevideov3 |

All models take a 256x256 RGB tile and output 1024x1024 RGB (4x upscale).
