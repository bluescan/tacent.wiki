Tacent supports 4 different methods of image colour quantization. Quantization is the process of selecting a subset of colours (N) from a space of colours (K) where N < K. Basically an attempt to create a good palette. This is a hard problem as it relates to human perception and how the human eye responds to different frequencies. The 4 algorithms in use by Tacent are:
1. Fixed.  This is only here for completeness. It is simply a fixed palette. It is not adaptive since it does not attempt to inspect the image pixels to generate the best palette.
2. NeuQuant.  This is a high quality quantizer that uses a neural net (Anthony Dekker, 1994). It works best on higher numbers of palette colours.
3. Scolorq/Spatial.  This is a slow but very high quality quantizer when choosing a small number of colours. This is the best choice when quantizing to 32 colours or fewer. It has dithering _built-in_ giving it an advantage for fewer colours. (Derrick Coetzee, 2006).
4. Wu.  Another high-quality quantiler for larger colour sets (128 and larger). Greedy orthogonal bipartition of RGB space. this algorithm is both fast and gives good results (Xiaolin Wu, 1995).

Below are some tests quantizing the same source image using the different methods. Fixed (non-adaptive) will always produce inferior results since it doesn't inspect the image pixels. 
| Original Image |
| -------------- |
![Dock512](https://user-images.githubusercontent.com/19311462/209552671-58e18610-f528-4233-96ed-69891f9825db.png)

The next 4 images are the results of quantizing to 256 colours (the maximum palette size for the quantizers). Neu and Wu both did a great job. Wu looks like it spead the blue banding out a bit more, while Neu has a smoother gradient except where the sky gets brighter. It is unclear to me which one looks better. SColorQ produced the most banding (of the 3 adaptive methods) and took a really (really) long time to run.
| Neu Quant 256 Colour | Wu 256 Colour |
| -------------------- | ------------- |
![Written_QuantizedNeu_256Colours](https://user-images.githubusercontent.com/19311462/209553513-70b65f2a-7d9d-4826-af0a-6a12b4d641c3.png) | ![Written_QuantizedWu_256Colours](https://user-images.githubusercontent.com/19311462/209553541-92b323e3-bdfc-4e79-a992-13c2fc7e8434.png) |

| SColorQ 256 Colour | Fixed 256 Colour |
| ------------------ | ---------------- |
![Written_QuantizedSpatial_256Colours](https://user-images.githubusercontent.com/19311462/209553528-4012c526-d208-465d-84b2-65ea7d5c57f9.png) | ![Written_QuantizedFixed_256Colours](https://user-images.githubusercontent.com/19311462/209577723-8009b155-9c81-4f59-b49c-5e410fdcc52d.png) |

The story changes a bit when we reduce the number colours to 32. Below you can see SColorQ producing the best results, although Wu still does a really good job.
| Neu Quant 32 Colour | Wu 32 Colour |
| ------------------- | ------------ |
![Written_QuantizedNeu_032Colours](https://user-images.githubusercontent.com/19311462/209580197-5a91dd6f-489a-47a5-9b80-6781ba6a5ecb.png) | ![Written_QuantizedWu_032Colours](https://user-images.githubusercontent.com/19311462/209580207-25932be3-19f4-4e10-a37a-595e425fbfe8.png) |

| SColorQ 32 Colour | Fixed 32 Colour |
| ----------------- | --------------- |
![Written_QuantizedSpatial_032Colours](https://user-images.githubusercontent.com/19311462/209580222-b4baa3d4-32ef-4770-a3a7-51d99e6444f8.png) | ![Written_QuantizedFixed_032Colours](https://user-images.githubusercontent.com/19311462/209580229-a70928de-19e0-4944-8914-0e00feb5474b.png) |

The following 4 animated pngs show how the different algorithms converge over the first 100 colours. They all start at 2 colours and end at 100. Animations are running at 10 FPS with a 3 second pause on the first and last frame. On the final frame SColorQ is still producing better results than both Neu and Wu, however it's very slow -- you get to choose between quality and speed up to ~200 colours -- at least with this test image. After that mark Wu looks, to me, like it pulls ahead (unfortunately a 256-colour progression produced filesizes too big for the wiki).
| Neu Quant Progression | Wu Progression |
| --------------------- | -------------- |
![MultiFramePause](https://user-images.githubusercontent.com/19311462/209580756-aca9536c-d857-4ae5-89b0-7bc8ec6e5553.png) | ![MultiFramePause](https://user-images.githubusercontent.com/19311462/209580776-101504a1-a958-45bd-810d-18e1624d99a5.png)

| SColorQ Progression | Fixed Progression |
| ------------------- | ----------------- |
![MultiFramePause](https://user-images.githubusercontent.com/19311462/209580792-91fcd0b1-ef34-4e35-b1cc-fe9dcabec098.png) | ![MultiFramePause](https://user-images.githubusercontent.com/19311462/209580796-0fffb541-110e-44ad-8690-1281b790b0ae.png)
