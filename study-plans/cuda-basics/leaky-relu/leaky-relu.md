# Leaky ReLU

ReLU maps every negative input to zero. **Leaky ReLU** keeps a slope on the negative side of the curve, so a negative input can still affect the output. The parameter $\alpha$ controls that slope.

## Why the negative slope matters

During training, the slope of an activation affects how much of the gradient reaches the preceding layer. On the negative side of ReLU, the curve is flat. A small change in a negative input leaves the output at zero, so the gradient through that activation is also zero.

A neuron that receives negative inputs for every training example can stop learning through this path. This is known as the **dying ReLU** problem.

With a positive slope of 0.1, a negative input passes through one tenth of the incoming gradient. This gives the neuron a way to keep learning even when its input is negative.

## How the slope changes the output

| Input | ReLU | Leaky ReLU with α = 0.1 |
|---|---|---|
| −5 | 0 | −0.5 |
| −2 | 0 | −0.2 |
| 0 | 0 | 0 |
| 3 | 3 | 3 |

The slope affects only the negative side. An input of −5 becomes −0.5 with a slope of 0.1 and −0.05 with a slope of 0.01.

Small positive slopes are common in neural networks. This exercise allows any finite nonnegative slope. Three cases help explain that range.

- **At zero**, the activation behaves exactly like ReLU.
- **At one**, every input passes through unchanged.
- **Above one**, negative values grow in magnitude. With a slope of 2, an input of −5 becomes −10.

## One slope for the entire vector

The input vector contains one value per position, while the slope is a single number called a **scalar**. The kernel receives that number by value, so every thread uses the same slope for the entire launch.

Two threads can produce different outputs because they read different input elements. Neither thread needs the other’s result to determine how much to scale its own value.