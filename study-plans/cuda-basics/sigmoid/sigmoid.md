# Sigmoid

The **sigmoid** function converts a real-valued score into a number between zero and one. In binary classification, a model can use this value as its estimated probability of the positive class.

## How the score affects the output

A score of zero gives equal weight to the two possible outcomes. A positive score moves the output toward one, while a negative score moves it toward zero.

$$
\sigma(x)=\frac{1}{1+e^{-x}}
$$

Here $x$ is the score and $e$ is the base of the natural logarithm. As the score increases, the exponential term gets smaller, bringing the denominator closer to one.

| Score | Sigmoid output |
|---|---|
| −4 | 0.0180 |
| −2 | 0.1192 |
| 0 | 0.5000 |
| 2 | 0.8808 |
| 4 | 0.9820 |

Opposite scores give complementary results. The outputs for −2 and 2 add up to one.

## Why the curve flattens

Increasing the score from 0 to 2 changes the output by about 0.38. Increasing it by another two points changes the output by only about 0.10.

This flattening near either end of the curve is called **saturation**. In these regions, even a substantial change in the input may have little effect on the output. During training, the small slope also reduces the gradient that passes back through the activation.

## What a GPU thread computes

Each score is transformed independently. Changing one score leaves every other output unchanged. For example, three scores of zero produce three values of 0.5. There is no requirement for the values in the vector to add up to one.

The buffers in this exercise store **32-bit floating-point values**. In exact arithmetic, the curve approaches zero and one without reaching them for any finite score. On the GPU, the result can round to an endpoint. For example, at a score of 20, the mathematical result is about 0.999999998, which rounds to 1 in this format.