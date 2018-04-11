
## Baseline Architecture
### Encoder
  * input layer of 9146, float32 coded, {0, 1, 2} values
  * 200 unit fully connected with ReLU
  * batch norm
  * 200 unit fully connected with ReLU
  * dropout with 0.1
  * fully connected layer for 25-dimensional $\mu$; fully connected layer with softplus for 25-dimensional $\Sigma$

### Decoder
  * input layer of 25-dimensial float32 values sampled from $MVN(\mu, \Sigma)$
  * 200 unit fully connected with ReLU
  * batch norm
  * 200 unit fully connected with ReLU
  * logits are a fully connected layer input to a binomial tfd variable


### Params. 
Latent dimension: 25. 
Batch size: 1000
Optimizer: ADAM with learning rate 0.0001


### Notes:
04.10.2018:
  * Gradients are blowing up and `elbo` goes to `NaN`
  * Lowering learning rate to 0.0001 helps: `elbo` goes to `NaN` at a later epoch
  * Decreasing batch size from 1000 to 500: does not help
  * Decreasing batch size from 1000 to 500, and changing all dense inputs to ELU's: does not help
  * Changing to ELU's and adding a batch norm step prior to dense layer on encoder input: more stable but elbo still collapses.
  * Keeping the batch-norm-on-input, testing out SELU's:


