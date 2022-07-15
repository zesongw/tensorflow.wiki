## Install Dependencies

1. Build WebNN-native with OpenVINO backend by following the [build instructions](https://github.com/webmachinelearning/webnn-native#build-and-run). **For now, please build after command** 

   ```bash
   git checkout 3276a97926019d7e2bce87afaf991bb403e5f67b
   ```

2. Setup environment variable `WEBNN_NATIVE_DIR=<path_to_WebNN-native>`
3. Install bazel-5.1.1 by following the [Installing Bazel](https://docs.bazel.build/versions/main/install.html)
4. Install Java for unit test

## Build

* Get the code with

```bash
git clone https://github.com/huningxin/tensorflow.git
```

* Then switch to the branch by

```bash
git checkout webnn_delegate_0.2.0
```
* Run the `configure` according to the platform, which needs specify python3 path and the other options can be left with default settings.

* Build the WebNN delegate with

```bash
# Windows
bazel build -c opt --linkopt="/FORCE:MULTIPLE" //tensorflow/lite/delegates/webnn:webnn_external_delegate_obj.dll --verbose_failures
```

```bash
# Linux
bazel build -c opt //tensorflow/lite/delegates/webnn:webnn_external_delegate_obj --verbose_failures
```

## Benchmark

Build the benchmark tool with

```bash
bazel build -c opt tensorflow/lite/tools/benchmark:benchmark_model
```
Benchmark the target tflite model with
```bash
# Linux
bazel-bin/tensorflow/lite/tools/benchmark/benchmark_model --graph=<path_to_your_model> \
--external_delegate_path=bazel-bin/tensorflow/lite/delegates/webnn/libwebnn_external_delegate_obj.so
```

```bash
# Windows
bazel-bin\tensorflow\lite\tools\benchmark\benchmark_model.exe --graph=<path_to_your_model> --external_delegate_path=bazel-bin\tensorflow\lite\delegates\webnn\webnn_external_delegate_obj.dll
```

The output will be like

```bash
WebNN delegate: WebNN device set to 0.
INFO: Created TensorFlow Lite WebNN delegate for device Default and power Default.
Explicitly applied EXTERNAL delegate, and the model graph will be completely executed by the delegate.
The input model file size (MB): 13.9898
Initialized session in 552.93ms.
Running benchmark for at least 1 iterations and at least 0.5 seconds but terminate if exceeding 150 seconds.
count=200 first=7338 curr=2876 min=1850 max=7338 avg=2460.38 std=623

Running benchmark for at least 50 iterations and at least 1 seconds but terminate if exceeding 150 seconds.
count=398 first=3377 curr=2978 min=1853 max=4880 avg=2462.67 std=474

Inference timings in us: Init: 552930, First inference: 7338, Warmup (avg): 2460.38, Inference (avg): 2462.67

```

You can test without the `external_delegate_path` flag to compare the performance.

## Unit Test
The unit tests cover 20 operator of WebNN delegate for now.
Run command

```bash
bazel test --build_tests_only --test_output=all //tensorflow/lite/delegates/webnn:all
```

The unit test is based on google test, so you can add related test args by`--test_args` flag like:

```bash
bazel test --build_tests_only --test_output=all --test_arg=--gtest_filter="*Relu*" //tensorflow/lite/delegates/webnn:all 
```

It will generate the result like

```bash
Executed 20 out of 20 tests: 19 tests pass and 1 fails locally.
INFO: Build completed, 1 test FAILED
```

