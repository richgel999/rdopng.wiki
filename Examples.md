* joker_768: 768x432 24bpp

Original image: 370,990 bytes, 8.9 bits/pixel (encoded with lodepng)

![joker_768](https://github.com/richgel999/rdopng/blob/main/examples/joker_768.png)

RDO PNG: 186,413 bytes, 4.495 bits/pixel

```rdopng joker_768.png -level 6 -two_pass -lambda 1000```

![joker_768](https://github.com/richgel999/rdopng/blob/main/examples/joker_768_2_rdo.png)

Statistics:

```
RGB    Max:  63 Mean: 1.299 RMS: 2.303 PSNR: 40.885 dB
R      Max:  63 Mean: 1.219 RMS: 2.143 PSNR: 41.511 dB
G      Max:  20 Mean: 0.906 RMS: 1.589 PSNR: 44.109 dB
B      Max:  47 Mean: 1.773 RMS: 2.966 PSNR: 38.689 dB
Y 709  Max:  20 Mean: 0.885 RMS: 1.520 PSNR: 44.494 dB
```

Delta image:

![joker_768](https://github.com/richgel999/rdopng/blob/main/examples/joker_768_2_delta.png)

RDO PNG: 149,135 bytes, 3.569 bits/pixel

```rdopng joker_768.png -level 6 -two_pass -lambda 2000```

![joker_768](https://github.com/richgel999/rdopng/blob/main/examples/joker_768_rdo.png)

Statistics:

```
RGB    Max:  53 Mean: 1.712 RMS: 2.832 PSNR: 39.090 dB
R      Max:  53 Mean: 1.650 RMS: 2.731 PSNR: 39.405 dB
G      Max:  24 Mean: 1.261 RMS: 2.064 PSNR: 41.837 dB
B      Max:  53 Mean: 2.226 RMS: 3.513 PSNR: 37.218 dB
Y 709  Max:  21 Mean: 1.209 RMS: 1.957 PSNR: 42.301 dB
```
             
Delta image:

![joker_768](https://github.com/richgel999/rdopng/blob/main/examples/joker_768_delta.png)

