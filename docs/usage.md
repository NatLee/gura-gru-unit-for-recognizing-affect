[Back to the README](../README.md)

# Usage

Get the data first: see [Running the old code](../README.md#running-the-old-code).

## Usage

1. Build the image for this task

```bash
docker-compose build
```

2. Make tokenizer with your data in the folder `./data`.

    ```bash
    docker run --rm \
    --name sentiment-tokenizer \
    -v $(pwd)/src:/src \
    -v $(pwd)/data:/data \
    -v $(pwd)/model:/model \
    sentiment-image:latest \
    bash -c "python make-tokenizer.py"
    ```

3. Train the sentiment model.

    ```bash
    docker run --rm \
    --name sentiment-runner \
    -v $(pwd)/src:/src \
    -v $(pwd)/data:/data \
    -v $(pwd)/model:/model \
    sentiment-image:latest \
    bash -c "python main.py --mpqa"
    ```

    You can run with all dataset at once. Just change the last line to the following:
    ```bash
    python -i main.py --imdb --sst2 --mpqa --mr --subj --anime
    ```

4. (Optional) Make an auto-training for getting stable model in accuracy.

    ```bash
    docker run --rm \
    --name sentiment-runner \
    -v $(pwd)/src:/src \
    -v $(pwd)/data:/data \
    -v $(pwd)/model:/model \
    sentiment-image:latest \
    bash -c "python command.py"
    ```

5. (Optional) Evaluate and inference the model.
    ```bash
    docker run --rm \
    --name sentiment-evaluate \
    -v $(pwd)/src:/src \
    -v $(pwd)/data:/data \
    -v $(pwd)/model:/model \
    sentiment-image:latest \
    bash -c "python evaluate.py"
    ```

    You'll get matrices like this:
    ```
    2023-05-12 15:28:33.054 | INFO     | dataLoader:loadOfficialIMDB:128 - Load official IMDB data.
    2023-05-12 15:28:33.053 | INFO     | __main__:<module>:55 - Model file path -> /model/modelOurs/imdb-epoch_0003-acc_0.7628-valAcc_0.7310.h5
     2048/25000 [=>............................] - ETA: 4s
    ...
    25000/25000 [==============================] - 56s 2ms/step
    2023-05-12 15:29:40.376 | INFO     | __main__:predict:50 - 0.73096
    2023-05-12 15:29:40.444 | INFO     | __main__:predict:51 -               precision    recall  f1-score   support

        Negative       0.73      0.72      0.73     12500
        Positive       0.73      0.74      0.73     12500

        accuracy                           0.73     25000
    macro avg       0.73      0.73      0.73     25000
    weighted avg       0.73      0.73      0.73     25000

    ```
