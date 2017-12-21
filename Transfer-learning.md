
* https://www.pyimagesearch.com/2017/12/18/keras-deep-learning-raspberry-pi/
* https://towardsdatascience.com/how-to-train-your-own-object-detector-with-tensorflows-object-detector-api-bec72ecfe1d9

* https://www.pyimagesearch.com/2017/12/11/image-classification-with-keras-and-deep-learning/
* https://www.pyimagesearch.com/2017/12/04/how-to-create-a-deep-learning-dataset-using-google-images/

* https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/using_your_own_dataset.md
* https://github.com/tensorflow/models/blob/master/research/object_detection/dataset_tools/create_pascal_tf_record.py

* https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/configuring_jobs.md
* https://github.com/tensorflow/models/blob/master/research/object_detection/samples/configs/ssd_mobilenet_v1_coco.config

* https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/exporting_models.md


```
docker run -i -t -v $(pwd):/santa ubuntu:16.04 /bin/bash
```

```
apt-get update
apt-get install -y git
git clone https://github.com/salekd/rpizero_smart_camera3.git
git clone https://github.com/tensorflow/models.git

apt-get install -y wget
wget http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_11_06_2017.tar.gz
tar -zxvf ssd_mobilenet_v1_coco_11_06_2017.tar.gz

apt-get install -y python-pip python-dev build-essential
pip install tensorflow
pip install Pillow
pip install matplotlib

apt-get install -y protobuf-compiler
cd /models/research/
protoc object_detection/protos/*.proto --python_out=.
export PYTHONPATH=$PYTHONPATH:`pwd`:`pwd`/slim

apt-get install -y python-tk

python /models/research/object_detection/train.py \
--logtostderr \
--pipeline_config_path=ssd_mobilenet_v1_coco.config\
--train_dir=train_dir

python /models/research/object_detection/export_inference_graph.py \
--input_type image_tensor \
--pipeline_config_path train_dir/pipeline.config \
--trained_checkpoint_prefix train_dir/model.ckpt-1000 \
--output_directory ssd_mobilenet_santa