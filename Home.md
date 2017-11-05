Welcome to the caffe2-opencv-ndkcamera wiki!

> (This wiki is trying to explain the app's major steps, especially the app's activity life-cycle, assuming no prior android development knowledge)

# Prerequisite 
> I was a total newbie to android development two months ago, I found these docs very helpful.
Here goes the list,
- [Android App Activity Lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle.html)
- [how to debug ndk app](https://developer.android.com/studio/debug/index.html)
- [NDK basics](https://developer.android.com/ndk/guides/index.html)
- [how to use CMake](https://developer.android.com/ndk/guides/cmake.html)

# program workflow explanation
## 1 - initialisation
Looking at ViewActivity.java, especially this method called [onCreate](https://github.com/yge58/caffe2-opencv-ndkcamera/blob/96ad9389aff26f0daa8691f0f3d2861584b233a3/texture-view/src/main/java/com/sample/textureview/ViewActivity.java#L64). 

First, we set up layout by calling setContentView. The whole layout contains basic textureView and textbox.

Next, we call [SetUpNeuralNetwork](https://github.com/yge58/caffe2-opencv-ndkcamera/blob/96ad9389aff26f0daa8691f0f3d2861584b233a3/texture-view/src/main/java/com/sample/textureview/ViewActivity.java#L276) to prepare pretrained data for caffe.

This is all happened in another background thread which is an asynchronous task at NDK [initCaffe2](https://github.com/yge58/caffe2-opencv-ndkcamera/blob/96ad9389aff26f0daa8691f0f3d2861584b233a3/texture-view/src/main/cpp/android_main.cpp#L49).

Finally, we request camera permission by calling [createTextureView](https://github.com/yge58/caffe2-opencv-ndkcamera/blob/96ad9389aff26f0daa8691f0f3d2861584b233a3/texture-view/src/main/java/com/sample/textureview/ViewActivity.java#L214) which then call [onSurfaceTextureAvailable](https://github.com/yge58/caffe2-opencv-ndkcamera/blob/96ad9389aff26f0daa8691f0f3d2861584b233a3/texture-view/src/main/java/com/sample/textureview/ViewActivity.java#L104) which does two things basically,

1.  [call createCamera NDK](https://github.com/yge58/caffe2-opencv-ndkcamera/blob/96ad9389aff26f0daa8691f0f3d2861584b233a3/texture-view/src/main/cpp/android_main.cpp#L106).

2.  [call onPreviewSurfaceCreated] (https://github.com/yge58/caffe2-opencv-ndkcamera/blob/96ad9389aff26f0daa8691f0f3d2861584b233a3/texture-view/src/main/cpp/android_main.cpp#L187). 
It does three things basically. First, create a camera session; Second, create a native image reader; Third, start preview.

Then we enter the app's main activity cycle, whenever a new frame is available, this method [onSurfaceTextureUpdated](https://github.com/yge58/caffe2-opencv-ndkcamera/blob/96ad9389aff26f0daa8691f0f3d2861584b233a3/texture-view/src/main/java/com/sample/textureview/ViewActivity.java#L203) is getting called every time whenever a frame is out. 
Inside this method, this is where we call caffe and get result from ndk. 


## 2 - run caffe 
### java side
### c++ side 

## 3 - display caffe result 
###
###



