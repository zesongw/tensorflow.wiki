## Build WebNN external delegate
### Install Dependencies

1. Build WebNN-native with OpenVINO backend by following the [build instructions](https://github.com/webmachinelearning/webnn-native#build-and-run). The current version is based on PR [context-based compute graph](https://github.com/webmachinelearning/webnn-native/pull/281)

2. Setup environment variable `WEBNN_NATIVE_DIR=<path_to_WebNN-native>`.  
 **On Windows, you should also give the path via `/` like `C:/webnn-native`** and  
 `set PATH=<path_to_WebNN-native>\out\Release;%PATH%`, this time set it with `\`. Without this step, you may encounter error `missing inference_engine_c_api.lib`
3. Install bazel-5.1.1 by following the [Installing Bazel](https://docs.bazel.build/versions/main/install.html)
4. (Optional) Install JDK from [Java Downloads](https://www.oracle.com/java/technologies/downloads/#java11) for unit test
5. (Linux only) Follow [setup for Linux](https://www.tensorflow.org/install/source#setup_for_linux_and_macos) to install Python and the TensorFlow package dependencies.
5. (Windows only) Follow [setup for windows](https://www.tensorflow.org/install/source_windows#setup_for_windows) to install  Python and the TensorFlow package dependencies, MSYS2 and Visual C++ Build Tools 2019.
### Build

* Get the code with

```bash
git clone https://github.com/huningxin/tensorflow.git
cd tensorflow
```

* Then switch to the branch by

```bash
git checkout webnn_delegate_0.2.0
```
* Run `./configure` for Linux or `python .\configure.py` for windows , which needs specify python3 path and the other options can be left with default settings.

* Build the WebNN delegate with

```bash
# Windows
bazel build -c opt --linkopt="/FORCE:MULTIPLE" //tensorflow/lite/delegates/webnn:webnn_external_delegate_obj --verbose_failures
```
It will generate file `bazel-bin\tensorflow\lite\delegates\webnn\webnn_external_delegate_obj.dll`
```bash
# Linux
bazel build -c opt //tensorflow/lite/delegates/webnn:webnn_external_delegate_obj --verbose_failures
```
It will generate file `bazel-bin/tensorflow/lite/delegates/webnn/libwebnn_external_delegate_obj.so`
### Benchmark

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
There are two flags `--num_runs=<num_to_run>` to run at least given number iterations and `--external_delegate_options='webnn_device:0'` to choose device (0:Default, 1:GPU and 2:CPU).  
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

### Unit Test
The unit tests cover 20 operators of WebNN delegate for now.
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
The failed test will be fixed after the WebNN-native PR is merged. 
If you don't choose the [permanent solution](https://www.intel.com/content/www/us/en/support/articles/000033440/software/development-software.html) on Windows, please run command
```
bazel build --build_tests_only //tensorflow/lite/delegates/webnn:all
cd bazel-bin\tensorflow\lite\delegates\webnn
for /r %i in (*test.exe) do (%i)
```
### How does Webnn delegate call WebNN-native
#### Node environment
* In the `WORKSPACE`, it loads the "webnn_native_project" from
the [webnn.bzl](https://github.com/huningxin/tensorflow/blob/webnn_delegate_0.2.0/third_party/webnn/webnn.bzl)
. It creates symbolicol link for `WEBNN_NATIVE_DIR` as  webnn-native and includes the related files.  
* In [webnn_delegate](https://github.com/huningxin/tensorflow/blob/webnn_delegate_0.2.0/tensorflow/lite/delegates/webnn/webnn_delegate.cc), the delegate creates the context by `Instance` defined in [WebnnNative.h](https://github.com/webmachinelearning/webnn-native/blob/main/include/webnn/native/WebnnNative.h)  
* In function `Subgraph::Create()`, it will generate an instance of `wnn::GraphBuilder` defined in  `webnn_cpp.h`(define the namespace wnn) and build the graph with method `Build()` then initialize with the context and graph.  
* In `Subgraph::Invoke()` the graph is computed by calling  `wnn::Context::ComputeSync()`.
#### Emscripten environment
* The context is generated by calling `emscripten_webnn_create_context()` which is defined in [emscripten/html5_webnn.h](https://github.com/huningxin/emscripten/blob/webnn_3.1.4_tflite_support/system/include/emscripten/html5_webnn.h). 
* The files in [`webnn`](https://github.com/huningxin/emscripten/tree/webnn_3.1.4_tflite_support/system/include/webnn) declares the same functions as WebNN-native, and [library_webnn.js](https://github.com/huningxin/emscripten/blob/webnn_3.1.4_tflite_support/src/library_webnn.js) implements the functions on top of the browser's native JS WebNN implementation in [webnn-polyfill](https://github.com/webmachinelearning/webnn-polyfill).
## Run in the Node environment
In the Node environment, you can leverage external delegate mechanism:
> An external delegate is a special Tensorflow Lite delegate that is simply initialized from loading a dynamic library which encapsulates an actual Tensorflow Lite delegate implementation. 
### Install the OpenVINO toolkit  
Please follow this guide to [Install OpenVINO™ Runtime](https://docs.openvino.ai/latest/openvino_docs_install_guides_install_runtime.html) and configure the environment. **Be sure to install the 2021.4.2 LTS runtime version, as other versions may not be compatible.**
On Windows, if you choose to use [permanent solution](https://www.intel.com/content/www/us/en/support/articles/000033440/software/development-software.html)
you need to set `PATH=<webnn_libs_path>;%PATH%`, where webnn_libs_path is the local directory of [WebNN libs path](https://github.com/tensorflow/sig-tfjs/tree/main/webnn-tflite-delegate/cc_lib/win32_x64). Since it has some same files with `<path_to_WebNN-native>\out\Release` of the previous section, please make sure to insert the path on top of it.
### Verify the WebNN Delegate is working
To verify that the WebNN delegate is working correctly, run the integration tests for the [webnn-tflite-delegate package](https://github.com/tensorflow/sig-tfjs/tree/main/webnn-tflite-delegate) found in the root directory of the repository.  
Get the code with
```
git clone https://github.com/tensorflow/sig-tfjs.git
cd sig-tfjs
```
To run the integration tests, run these commands in the package's directory:
```bash
# In webnn-tflite-delegate/
npx yarn
npx yarn test-integration
```
You should see an output like this:
```bash
WebNN delegate: WebNN device set to 0.
INFO: Created TensorFlow Lite WebNN delegate for device Default and power Default.

============================
Hi there 👋. Looks like you are running TensorFlow.js in Node.js. To speed things up dramatically, install our node backend, which binds to TensorFlow C++, by running npm i @tensorflow/tfjs-node, or npm i @tensorflow/tfjs-node-gpu if you have CUDA. Then call require('@tensorflow/tfjs-node'); (-gpu suffix for CUDA) at the start of your program. Visit https://github.com/tensorflow/tfjs-node for more details.
============================
label: wine bottle
score:  0.934505045413971
.


1 spec, 0 failures
Finished in 0.446 seconds
Randomized with seed 58441 (jasmine --random=true --seed=58441)
Done in 8.07s.
```
If the OpenVINO toolkit environment is not set correctly, you may see an output like this:
```powershell
# On Windows
error Command failed with exit code 3221225477.
```
or 
```shell
# On Linux
SIGSEGV (exit code 139)
```
make sure you configure the environment variables of your shell as described in the installation instructions for [Linux](https://docs.openvino.ai/latest/openvino_docs_install_guides_installing_openvino_linux.html#step-3-configure-the-environment) or [Windows](https://docs.openvino.ai/latest/openvino_docs_install_guides_installing_openvino_windows.html#step-2-configure-the-environment) ( [permanent solution](https://www.intel.com/content/www/us/en/support/articles/000033440/software/development-software.html)), or by running the setupvars.sh (Linux) or setupvars.bat (Windows) command located in the [webnn-tflite-delegate](https://github.com/tensorflow/sig-tfjs/tree/main/webnn-tflite-delegate) directory.
### Installing 
you can install the webnn-tflite-delegate package with 
```bash
npm i --save webnn-tflite-delegate
```
### Usage
import the delegate
```javascript
const {WebNNDelegate, WebNNDevice} = require('webnn-tflite-delegate');
```
Register the WebNN delegate while loading a TFLite model in tfjs-tflite-node by adding it to the list of delegates in the TFLite options:
```javascript
const model = await loadTFLiteModel(modelPath, {
  delegates: [new WebNNDelegate({webnnDevice: WebNNDevice.CPU})],
});
```
## Run in the Web Browser environment
In the Web environment, you can utilize the [model runner](https://github.com/huningxin/tflite-support/tree/webnn_delegate/tensorflow_lite_support/web/tflite_model_runner) mechanism, which can pack up the delegate to `js` and `wasm` files using bazel and emsdk.  
* The patch `tensorflow_lite_webnn_delegate.patch` includes the WebNN delegate implementation. The current version is
 based on branch [webnn_delegate_0.2.0](https://github.com/huningxin/tensorflow/tree/webnn_delegate_0.2.0). To get the latest patch, delete the lines below `tf_workspace0()` in [WORKSPACE](https://github.com/huningxin/tensorflow/blob/webnn_delegate_0.2.0/WORKSPACE) and all `"@webnn_native_project//:webnn-native",` in [BUILD](https://github.com/huningxin/tensorflow/blob/webnn_delegate_0.2.0/tensorflow/lite/delegates/webnn/BUILD), then create a commit.  
Run command 
```
git diff 314479be97046e0db0ff7662b1fbdb17af2ef4b... > tensorflow_lite_webnn_delegate.patch
```
* `emscripten_webnn_support.patch`: WebNN support of emscripten. The current version is based on branch [webnn_3.1.4_tflite_support](https://github.com/huningxin/emscripten/tree/webnn_3.1.4_tflite_support). Generated by 
```
git diff 14cd48e6ead13b02a79f47d... > emscripten_webnn_support.patch
```
* `emsdk.patch`: workaround the frozen cache setting of emscripten so WebNN support can be regenerated. As the cache is cleared, **the first yarn build would fail. Please rerun, it would succeed.**  
If you meet errors about missing file, please build after command `bazel clean --expunge`.  
The model runner now utilizes [web worker](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers). The main thread sends image infos to the worker and the worker will infer with sync API.
### Install dependencies
1. Install [bazel-3.7.2](https://docs.bazel.build/versions/main/install.html)  
2. Get the code with 
```
git clone https://github.com/huningxin/tflite-support
cd tflite-support
git checkout webnn_delegate_0.2.0
```
Then fetch the [PR](https://github.com/huningxin/tflite-support/pull/4)  
3. In the `tensorflow_lite_support/web/tflite_model_runner/demo` folder run command 
```
yarn
```
 it will install [webnn-native/node](https://github.com/webmachinelearning/webnn-native/tree/main/node). In postinstall, it will install the dependencies for OpenVINO, which needs `sudo`  privilege.
### Build WASM related files
Run command 
```
yarn build
```  
It will build 3 targets through bazel and then copy the related `*.js` and `*.wasm` files to the `dist` folder.
* tflite_model_runner.* implement the model runner.
* tflite_model_runner_wasm.cc sets up the WASM related bindings.
* The [BUILD](https://github.com/huningxin/tflite-support/blob/webnn_delegate/tensorflow_lite_support/web/tflite_model_runner/cc/BUILD) file uses the wasm_cc_binary rule to build the WASM module. It is currently linking with [XNNPACK](https://github.com/jinjingforever/tflite-support/blob/master/tensorflow_lite_support/web/tflite_model_runner/cc/BUILD#L57), with WASM SIMD and multi-threading [turned on](https://github.com/jinjingforever/tflite-support/blob/master/tensorflow_lite_support/web/tflite_model_runner/cc/BUILD#L65-L66).
### Start with browser environment
Run command
 ```
yarn start
```  
The delegate uses [`webnn-polyfill`](https://github.com/webmachinelearning/webnn-polyfill) mechanisms, so it copies all files from `src` and the entire folder of `webnn-polyfill`. Then, it starts a http-server, serving `dist/`. You can view the sample in browser by visiting the given host like ```http://127.0.0.1:8080```.  
The EMSCRIPTEN_BINDINGS of has three fileds:
1. field("numThreads",
          &tfweb::generic::TFLiteWebModelRunnerOptions::num_threads). This field is inferred from `navigatoror.hardwareConcurrency`
2. field("enableWebNNDelegate",
          &tfweb::generic::TFLiteWebModelRunnerOptions::enable_webnn_delegate). This field can decide weather to use the webnn delegate.
3. field("webNNDevicePreference",
          &tfweb::generic::TFLiteWebModelRunnerOptions::webnn_device_preference). This field can be set to "default", "gpu" and "cpu".
  
When creating the modelRunner, these options can be passed to plug in the delegate.
### Start with electron environment
To enable the features, please install libtbb by ```sudo apt-get install libtbb-dev```  
Run command
```
yarn run electron
```
This command copy the folders and set `LD_LIBRARY_PATH=./node_modules/webnn-node/build/Release` then execute electron in current folder. The electron environment utilizes WebNN-native [node addon](https://github.com/webmachinelearning/webnn-native/tree/main/node).
In worker, it will change the backend to `webnn-node`.  
To update the addon, please build the addon and copy the `*.so` files in `webnn-native\node\build` and `webnn_node.node` in `webnn-native\node\build\Release` to `tflite-support\tensorflow_lite_support\web\tflite_model_runner\demo\deps\webnn-native\node\build\Release`  
You can also run ```yarn run electron-packager``` to build an electron.js app of this demo. 
### Usage
See the [script.js](https://github.com/huningxin/tflite-support/blob/webnn_delegate/tensorflow_lite_support/web/tflite_model_runner/demo/src/script.js) and [worker.js](https://github.com/zesongw/tflite-support/blob/webnn_delegate_0.2.0/tensorflow_lite_support/web/tflite_model_runner/demo/src/worker.js) file for details about how things are used from the JS side.