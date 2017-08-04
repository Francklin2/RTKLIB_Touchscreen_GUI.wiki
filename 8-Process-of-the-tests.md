These results were obtained during a three weeks long project.

We had two different methods to make our tests: one for the RTK kinematic and another one for the others.
For the RTK kinematic, we draw a line, defined by known points, and we let the receptor run the long of it. We then calculated the distance between a point, saved with the “save_points” function, and its coordinates on the line to get our results.
For the other, the global idea was to let the receptor run on a known point, and to compare the coordinates given by the Touchscreen with those of this point. We tested in different location, to determine if the cover had an impact on the result. 
For the RTK Static specifically, we have made a distance test by letting him run at different point, located at different distance from the base, but we didn’t go after 30 km.

Concerning the calculations, the first thing we had to do was to transform the coordinates of the receptor, given in WGS84, to match those of the known points in a different projection, Lambert-93. 
After that, we had two methods of calculation. The first was to make an average of all the data extracted from the .pos file, then to calculate the variation with the real coordinates, without forgetting to calculate the standard deviation, resulting from the saved points. The second was to calculate the variation between each saved point and the real coordinates, then to make an average and a standard deviation out of them. We’ve began with the first method, but the second would give us the maximum and the minimum of the variations. Therefore, we have conserved the second method.  After these tests we had to analyze all the data we had.  This analyze raised a strange systematic error, most of our measures had a 2 up to 3 meters error (instrument height removed).  Moreover our standard deviation seemed to be logic given the configuration used.  If we didn’t know why there was this error, we knew the calculation was efficient.
In order to check the quality of this gnss we decided to examine the standard deviation and not the precision compared to a known point. Here’s a sum up of all our measures in term of precision and deviation.

Here’s two graphs of our measures the  first one shows  the differences between a known point and a measure in absolute value. The second shows the deviations of those measures.

![res](https://lh6.googleusercontent.com/kFbEcC1rhgWC5oiZXcLu2HjyXPHcw9YZJKBw9ino83klHUlPgAE9aXs8nkRdzfv6VZ-0-pTg7CkhKq4=w1366-h638-rw)

![res2](https://lh6.googleusercontent.com/RuILiNDlXz3clt1KtFJoz-nL_4h-xE3xSGR3MfAlzZS8YBTgINSx-lPE8TRIsxP3zXj2XNRvtdsZ250=w1366-h638-rw)