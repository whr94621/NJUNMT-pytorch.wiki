We configure training with yaml file

## Training Configuration

The overview of the training configuration is like:
``` YAML
training_configs:
  max_epochs: 
  shuffle: 
  use_bucket:
  batching_key:
  batch_size:
  update_cycle:
  valid_batch_size:
  bleu_valid_batch_size:
  bleu_valid_max_steps:
  bleu_valid_warmup:
  bleu_valid_configs:
  disp_freq:
  save_freq:
  loss_valid_freq:
  bleu_valid_freq:
  early_stop_patience:
```
| Option      |   Help    |
| --- | --- |
| max_epochs   | maximum training epochs. |
| shuffle    |  whether to shuffle the whole data set after every epoch   |
| use_bucket | whether using bucket. Bucket try to put sentences with similar lengths into a batch |
| batching_key | the way to measure the size of a batch. Currently support "tokens" and "samples" |
| batch_size | the size of a batch according to ```batching_key``` |
| update_cycle | update parameters every N batches. Default is 1 |
| valid_batch_size | batch size when evaluationg loss on dev set. Always measured as "samples" |
| bleu_valid_batch_size | batch size when evaluating BLEU on dev set. Always measures as "samples" |
| bleu_valid_max_steps | maximum decoding steps when decoding on dev set. |
| bleu_valid_warmup | start to evaluate on dev set after N steps or epcoh. If $0 < N < 50$, N means number of epochs. Otherwise N means update steps. |
| num_kept_checkpoints | maximum numbers to keep checkpoints |
| bleu_valid_configs | configurations on how to compute BLEU. See \* for details|
| dis_feq | print information on tensorboard every N steps |
| save_freq | saving checkpoints every N steps |
| loss_valid_freq | evaluate loss on dev set every N steps |
| bleu_valid_freq | evaluate BLEU on dev set every N steps |
| early_stop_patience | stop training if N subsequence BLEU evaluation on dev set do not increase |

**\* bleu_valid_config**:

``` YAML
bleu_valid_configs:
  bleu_script:
  lowercase:
  postprocess:
```

| Option      |   Help    |
| --- | --- |
| bleu_script | possible choice: multi-bleu, multi-bleu-detok  |
| lowercase | whether to lowercase translation |
| postprocess | whether to do post-processing on translation, including detokenzing and re-casing  |
