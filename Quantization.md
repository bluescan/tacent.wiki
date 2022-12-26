Tacent supports 4 different methods of image colour quantization. Quantization is the process of selecting a subset of colours (N) from a space of colours (K) where N < K. Basically an attempt to create a good palette. This is a hard problem as it relates to human perception and how the human eye responds to different frequencies. The 4 algorithms in use by Tacent are:
1. Fixed.  This is only here for completeness. It is simply a fixed palette. It is not adaptive since it does not attempt to inspect the image pixels to generate the best palette.
2. NeuQuant.  This is a high quality quantiler that uses a neural net (Anthony Dekker, 1994). It works best on higher numbers of palette colours.
3. Scolorq/Spatial.  This is a slow but very high quality quantizer when choosing a small number of colours. This is the best choice when quantizing to 32 colours or fewer. It has dithering _built-in_ giving it an advantage for fewer colours. (Derrick Coetzee, 2006).
4. Wu.  Another high-quality quantiler for larger colour sets (128 and larger). Greedy orthogonal bipartition of RGB space. this algorithm is both fast and gives good results (Xiaolin Wu, 1995).


Below are some tests quantizing the same source image using the different methods. Fixed (non-adaptive) will always produce inferior results since it doesn't inspect the image pixels. 

| Original Image |
| -------------- |
![Dock512](https://user-images.githubusercontent.com/19311462/209552671-58e18610-f528-4233-96ed-69891f9825db.png)

The next 4 images are the results of quantizing to 256 colours (the maximum palette size for the quantizers). Neu and Wu are close, with Wu looking slightly better. SColorQ produced the more banding and took a really (really) long time to run.
| Neu Quant 256 Colour | Wu 256 Colour |
| -------------------- | ------------- |
![Written_QuantizedNeu_256Colours](https://user-images.githubusercontent.com/19311462/209553513-70b65f2a-7d9d-4826-af0a-6a12b4d641c3.png) | ![Written_QuantizedWu_256Colours](https://user-images.githubusercontent.com/19311462/209553541-92b323e3-bdfc-4e79-a992-13c2fc7e8434.png) |

| SColorQ 256 Colour | Fixed 256 Colour |
| ------------------ | ---------------- |
![Written_QuantizedSpatial_256Colours](https://user-images.githubusercontent.com/19311462/209553528-4012c526-d208-465d-84b2-65ea7d5c57f9.png) | ![Written_QuantizedFixed_256Colours](https://user-images.githubusercontent.com/19311462/209577723-8009b155-9c81-4f59-b49c-5e410fdcc52d.png) |

The story changes a bit when we reduce the number colours to 32. Here you can see SColorQ easily winning.


| NeuQuant 4 Colour | SColorQ 4 Colour |
| ----------------- | ---------------- |
![Written_PAL2BIT_neuquant](https://user-images.githubusercontent.com/19311462/208857825-4949939f-91b6-42eb-8504-1b1d7d7d66ca.png) | ![Written_PAL2BIT_scolorq](https://user-images.githubusercontent.com/19311462/208857854-405f019b-f625-4c38-8389-fb771d6b1148.png)

| NeuQuant 8 Colour | SColorQ 8 Colour |
| ----------------- | ---------------- |
![Written_PAL3BIT_neuquant](https://user-images.githubusercontent.com/19311462/208857871-52e617d9-15ff-41d5-be72-1ba756b025e4.png) | ![Written_PAL3BIT_scolorq](https://user-images.githubusercontent.com/19311462/208857891-9fb45a1f-e2b8-4b82-9f14-2876bb1212e7.png)

| NeuQuant 16 Colour | SColorQ 16 Colour |
| ------------------ | ----------------- |
![Written_PAL4BIT_neuquant](https://user-images.githubusercontent.com/19311462/208857914-fee49439-2ada-4690-93a3-c4c6f21f845b.png) | ![Written_PAL4BIT_scolorq](https://user-images.githubusercontent.com/19311462/208857927-023baeb4-3382-48e7-908a-528689dc5b21.png)

| NeuQuant 32 Colour | SColorQ 32 Colour |
| ------------------ | ----------------- |
![Written_PAL5BIT_neuquant](https://user-images.githubusercontent.com/19311462/208858298-0a961361-2576-4d5f-a802-9b0885d0754a.png) | ![Written_PAL5BIT_scolorq](https://user-images.githubusercontent.com/19311462/208858319-f04f58b2-eb65-458a-ad9e-69dbf74fd3bc.png)

| NeuQuant 64 Colour | SColorQ 64 Colour |
| ------------------ | ----------------- |
![Written_PAL6BIT_neuquant](https://user-images.githubusercontent.com/19311462/208871310-eeaee057-902f-4a2d-8f58-94864be4f85a.png) | ![Written_PAL6BIT_scolorq](https://user-images.githubusercontent.com/19311462/208871346-fd390309-f8c5-4451-9c79-de7e78ea0445.png)

| NeuQuant 128 Colour | SColorQ 128 Colour |
| ------------------ | ----------------- |
![Written_PAL7BIT_neuquant](https://user-images.githubusercontent.com/19311462/208871382-12013fb5-19ec-41e3-89cc-e90a39ba721a.png) | ![Written_PAL7BIT_scolorq](https://user-images.githubusercontent.com/19311462/208871408-a63f49ea-9a3a-4c1c-ad75-b824146e4167.png)

| NeuQuant 256 Colour | SColorQ 256 Colour |
| ------------------ | ----------------- |
![Written_PAL8BIT_neuquant](https://user-images.githubusercontent.com/19311462/208871429-6c10a872-1c84-4ffb-aa89-376f5db99a8a.png) | ![Written_PAL8BIT_scolorq](https://user-images.githubusercontent.com/19311462/208871458-f2f97142-51b0-4586-af96-1d595048f89a.png)
