# Tensorflow

### What is Tensorflow?

Tensorflow is an open source library created by the Google Brain Team created for numerical compuation and large-scale machine learning.
It uses Python as a readable and convenient front-end API for building programs using this framework, while executing computations using C++ for high performance.

### How does Tensorflow work?

Tensorflow allows developers to create and use **dataflow graphs** - structures that describe how data *flows* through a graph, or a series of *nodes*. Tensorflow uses the linear relationships between *tesnsors* - or mutidimensional vectors - you create in an application for computation.

- More information concerning Tensorflow and its applications can be seen in https://www.tensorflow.org/guide/tensors

### Creating a development environment
The code that I have used to learn machine learning is based on Python 3.7.6, using a Tensorflow library. It is highly recommended that
you use Python to learn ML since it is one of the most popular programming languages used in various papers concerning ML. Tensorflow,
along with pytorch, caffe, keras, etc. is the most popular ML library in Python utilized as well. This blog will **not** go over the basics
of Python, and readers are urged to have at least a rudimentary knowledge of Python 3 and object-oriented programming.

Steps to use my personal programming environment includes:
1. Install python3, add it to PATH and install pip3 in a Bash environment.
```
sudo apt-get install python3
sudo apt-get install python3-pip
```
2. Create and initialize a virtual python3 environment
```
python3 -m venv .venv
source .venv/bin/activate
//When done
deactivate
```
3. install tensorflow and matplotlib in virtual environment
```
pip3 install tensorflow
pip3 install matplotlib
```



# Code Explanation

### tensor.py

This code is my first step in learning Tensorflow and machine learning as a whole. Notable features in this code include
- tf.constant(*some number*, tf.float32)
  - Allows you to assign a variable a Tensorflow constant that is defined in the second parameter, which in this case is a 32bit float.
- tf.placeholder(tf.float32)
  - Allows you to assign a variable a Tensorflow variable at **runtime**, with its data type defined as the first parameter.
- sess = tf.Session()
  - Initializes a Tensorflow computation session. All runtime activities are executed in a session.
- sess.run()
  - Runs the graph you have created. Note: placeholders require a feed_dict that defines the variables in the session.

You can see in this code that Tensorflow is indeed a library that utilizes a graph of nodes in its computation. There is a visible *flow* in this program, and computations are always carried out only in sessions.
