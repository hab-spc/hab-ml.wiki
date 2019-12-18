# Training model for Prorocentrum detection
Here is an explanation of common flags that are set during experiments. You can find a more comprehensive list within the file `hab-spc/main.py`

The following params should generally always be set when running this file. They do have defaults, but use with caution:

- `--mode` specifies the mode of the model. This is either `train` or `val`.
- `--data_dir` specifies the absolute path to the directory containing the dataset csv files
- `--model_dir` specifies the absolute path to the directory containing or to save the model and other related items.
- `--gpu` specifies which GPU id to train on. Run nvidia-smi to determine which GPUs are available and find their respective ids. The Ids are numeric starting at 0.
- `--resume` specifies the absolute path to a model checkpoint to continue training or evaluate.
- `--log2file` specifies to log all sys.std.out to a log file if True. This can be found in the model directory according to the mode of the model.

Alternatively, if you are working through an IDE, you could make these parameter changes in `utils/config.py`, which will automatically configure the parameters for training the model.

An example prorocentrum classifier training that runs on GPU 0 with a learning rate of 0.001 for 5 epochs, which will be saved to `experiments/proro_run`

```python main.py --model_dir experiments/proro_run --gpu 0 --lr 0.001 --epochs 5 ```

Note that you have to be in the toplevel `hab-spc` repo dir to run this file.

# Visualizing Loss/Acc per print_freq/epoch
TensorboardX is incorporated into the model training script to visualize our metrics. 
To activate the visualization, an example is provided for model that was trained above, which was saved to `experiments/proro_run`.

```tensorboard --logdir experiments/proro_run```

This will update automatically after each print frequency.

# Testing model for Prorocentrum detection
By default, once training is done and saved to your specified `--model_dir`, it saves all of the model checkpoints and tensorboard events.

The evaluation is run by using the same script. As an example, the following command completes evaluation for the trained model above on the validation set and on the same GPU:

```python main.py --mode val --gpu 0 --resume experiments/proro_run/model_best.pth.tar```

The results will be saved to a `val.log`, while generated figures will be saved to a subdir `experiments/proro_run/figs/`.

# Generate Model Report
```
mkdir reports
cp report.ipynb reports/
```
Modify the following cells
```
sys.path.insert(0, str(Path('__file__').resolve().parents[3]))

from utils.report_generator import ReportGenerator
model_path = < FILL IN >
pred_path_with = < FILL IN >
report = ReportGenerator(csv_fname=pred_path_with,model_path=model_path)
```