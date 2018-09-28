We configure an NMT training task with a YAML file. Totally configuration can be split into three parts: data configuration, model configuration, and training configuration.

## Data Configuration
The overview of the training configuration is like:
``` YAML
data_configs:
  lang_pair:
  train_data:
  valid_data:
  bleu_valid_reference:
  vocabularies:
  max_len:
  num_refs:
```
| Option      |   Help    |
| --- | --- |
| lang_pair | Language directions of the translation model. It is the same format as the '--lang' option of sacrebleu (e.g. de-en). |
| train_data | Source and target training data.|
| valid_data | Source and target validation data. As this is used to compute loss, both files should be tokenized. |
| bleu_valid_reference | Reference data to compute BLEU. |
| vocabularies | See details below |
| max_len | Maximum length of sentence. |
| num_refs | Number of references. Default is 1. If the value is larger than 1 and bleu_valid_reference is 'xxx', the actual reference file should be xxx1, xxx2, ... |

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
| postprocess | whether to do post-processing on translation, including detokenizing and re-casing  |
