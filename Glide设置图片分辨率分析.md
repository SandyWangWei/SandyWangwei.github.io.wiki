### Glide设置制定分辨率分析


用Glide加载图片的时候，可能我们自己的分辨率加载需求，或者是说想要限制最大加载的图片分辨率，这时候可以使用RequestOptions.override，但是设置后是如何实现分辨率转换的呢，我们来一起看下。

首先我们调用加载图片接口之后执行submit，跳过中间接口调用，直接从SingleRequest#begin开始

```
assertNotCallingCallbacks();
    ...
    if (Util.isValidDimensions(overrideWidth, overrideHeight)) {
      onSizeReady(overrideWidth, overrideHeight);
    } else {
      target.getSize(this);
    }
```

发起请求之后传入设置好的图片尺寸，接着就开启真正加载图片的接口engine.load()

最终会执行相应的DecodeJob任务，执行的入口在GlideExecutor，该类主要是加载的线程管理，初始化时候设置了核心线程数以及最大加载线程

具体的流程如下：
DecodeJob.run  -->  DecodeJob#runWrapped --> ResourceCacheGenerator#startNext --> DataFetcher#loadData --> DecodeJob#onDataFetcherReady --> LoadPath#load --> DecodePath#decode --> StreamBitmapDecoder#decode --> Downsampler#decode --> Downsampler#decodeFromWrappedStreams -> Downsampler#calculateScaling

好了到这里咱们挺住，以上步骤就是从加载到解码的流程，最后的calculateScaling就是在计算解码之后的图片分辨率，以下我们具体看下如何计算：

```
//计算旋转角度，如果是90或者270需要将宽高换下
    if (degreesToRotate == 90 || degreesToRotate == 270) {
      exactScaleFactor = downsampleStrategy.getScaleFactor(sourceHeight, sourceWidth,
          targetWidth, targetHeight);
    } else {
      exactScaleFactor = downsampleStrategy.getScaleFactor(sourceWidth, sourceHeight, targetWidth, targetHeight);
    }
   ...
    }
```

getScaleFactor的实现分5中，其实就是图片的裁剪显示方式，有AtLeast AtMost CenterInside CenterOutside FitCenter,我们以默认的Atleast来举例说明下

```
@Override
    public float getScaleFactor(int sourceWidth, int sourceHeight, int requestedWidth,
        int requestedHeight) {
      int minIntegerFactor = Math.min(sourceHeight / requestedHeight, sourceWidth / requestedWidth);
      return minIntegerFactor == 0 ? 1f : 1f / Integer.highestOneBit(minIntegerFactor);
    }
```
可以看到，这计算缩放的方式就是取比例较小的一侧，比如 原图的尺寸是6000 * 2000 ，我们传入的override尺寸是1280*720 ，那么缩放因子就是2，那么最终的显示分辨率就是3000 * 1000

