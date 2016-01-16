== Video filter examples ==



== TestContextResizer == 


TestContextResizer lets you test the effect of the Context aware re-sizing filter on a picture. The algorithm is a fast approximation of the Seam Carving method (see http://en.wikipedia.org/wiki/Seam_carving).

Some examples are provided hereafter:

{{{
java -classpath kanzi.jar kanzi.test.TestContextResizer -strength=8 -debug -vertical -file=/tmp/lena.jpg
}}}
http://kanzi.googlecode.com/files/lena_seam_v_debug.png 

{{{
java -classpath kanzi.jar kanzi.test.TestContextResizer -strength=8 -debug -horizontal -file=/tmp/lena.jpg
}}}
http://kanzi.googlecode.com/files/lena_seam_h_debug.png

{{{
java -classpath kanzi.jar kanzi.test.TestContextResizer -strength=8 -vertical -file=/tmp/lena.jpg
}}}
http://kanzi.googlecode.com/files/lena_seam_v.png 

{{{
java -classpath kanzi.jar kanzi.test.TestContextResizer -strength=8 -horizontal -file=/tmp/lena.jpg
}}}
http://kanzi.googlecode.com/files/lena_seam_h.png 


Other:

http://kanzi.googlecode.com/files/Eiffel_original.jpg


Result without debug:

{{{
java -classpath kanzi.jar kanzi.test.TestContextResizer -strength=30 -vertical -file=/tmp/Eiffel_original.jpg -speedtest

Speed test set to true
Vertical set to true
File name set to '/tmp/Eiffel_original.jpg'
Strength set to 30%
Image dimensions: 730x456
Speed test
Accurate mode
Elapsed [ms]: 8159 (1000 iterations)
122 FPS
Fast mode
Elapsed [ms]: 8031 (1000 iterations)
124 FPS
}}}

http://kanzi.googlecode.com/files/Eiffel_seam_h.jpg 


Result with debug:

{{{
java -classpath kanzi.jar kanzi.test.TestContextResizer -strength=30 -vertical -debug -file=/tmp/Eiffel_original.jpg
}}}
http://kanzi.googlecode.com/files/Eiffel_seam_h_debug.jpg 

There is a -help command line option that explains what parameters can be modified.

The -debug option displays the seams to be removed.

The default strength is 10%.


== TestColorModel == 


TestColorModel lets you see how changing color spaces affects an image.
Several color model tranformations are performed (RGB to YCbCr442, YCbCr444, YSbSr442, YSbSr444, YcoCg444 and another reversible YUV).

The PSNR of the result of the round trip transform is provided.

E.G.

{{{
java -cp kanzi.jar  kanzi.test.TestColorModel c:\temp\lena.jpg
512x512
================ Test round trip RGB -> YXX -> RGB ================

XYZ - 444
PSNR : 47.160156
Speed test
Elapsed [ms] (1000 iterations): 4136

YCbCr - four taps - 420
PSNR : 46.589844
Speed test
Elapsed [ms] (1000 iterations): 6326

YCbCr - bilinear - 420
PSNR : 47.36035
Speed test
Elapsed [ms] (1000 iterations): 3545

YCbCr - DWT - 420
PSNR : 45.34082
Speed test
Elapsed [ms] (1000 iterations): 35589

YCbCr - built-in (bilinear) - 420
PSNR : 47.35742
Speed test
Elapsed [ms] (1000 iterations): 3485

YCbCr - 444
PSNR : 52.078125
Speed test
Elapsed [ms] (1000 iterations): 3060

YSbSr - four taps - 420
PSNR : 48.39453
Speed test
Elapsed [ms] (1000 iterations): 6115

YSbSr - bilinear - 420
PSNR : 49.48535
Speed test
Elapsed [ms] (1000 iterations): 3373

YSbSr - DWT - 420
PSNR : 49.805664
Speed test
Elapsed [ms] (1000 iterations): 35488

YSbSr - built-in (bilinear) - 420
PSNR : 49.532227
Speed test
Elapsed [ms] (1000 iterations): 3048

YSbSr - 444
PSNR : 65.41406
Speed test
Elapsed [ms] (1000 iterations): 2867

YCoCg - 444
PSNR : Infinite
Speed test
Elapsed [ms] (1000 iterations): 1278

Reversible YUV - 444
PSNR : Infinite
Speed test
Elapsed [ms] (1000 iterations): 1303
}}}

TestColorModel takes the image file as unique command line argument.


== TestSobelFilter ==

TestSobelFilter lets you apply a Sobel edge detection filter to an image.

E.G.

{{{
java -classpath kanzi.jar kanzi.test.TestSobelFilter /tmp/lena.jpg
}}}

http://kanzi.googlecode.com/files/sobel_input.png
http://kanzi.googlecode.com/files/sobel_output.png

TestSobelFilter takes the image file as unique command line argument.


== TestEffects ==

{{{
java -classpath kanzi.jar kanzi.test.TestMovingEffects /tmp/lena.jpg
}}}

This test applies live effects in moving windows to the provided image. The moving effects (Sobel, Bilateral, Gaussian, Lighting) are displayed below:

http://kanzi.googlecode.com/files/Lena_effects.png