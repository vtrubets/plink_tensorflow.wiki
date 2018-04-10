## Dense-net
### Arch
Encoder
  * input layer of 9146, float32 coded, {0, 1, 2} values
  * 200 unit fully connected with ReLU
  * batch norm
  * 200 unit fully connected with ReLU
  * dropout with 0.1
  * fully connected layer for 25-dimensional $\mu$; fully connected layer with softplus for 25-dimensional $\Sigma$

Decoder
  * input layer of 25-dimensial float32 values sampled from $MVN(\mu, \Sigma)$
  * 200 unit fully connected with ReLU
  * batch norm
  * 200 unit fully connected with ReLU
  * logits are a fully connected layer input to a binomial tfd variable


## Params
Latent dimension: 25
Batch size: 1000 - fails with NaN around epoch 24
Batch size: 500 - fails with NaN around epoch 13
Learning rate: 0.0001 - fails with above batch sizes
