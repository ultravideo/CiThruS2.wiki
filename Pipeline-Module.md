The code of CiThruS2 includes a highly extensible data pipeline module which can be used to construct your own data pipelines and extract or import data in exactly the format you need. Creating your own pipelines will require extending the CiThruS2 code. You can use the existing pipeline construction code in ViewSynthesizer.cpp and VideoTransmitter.cpp as reference for how to implement your own.

The figure below illustrates one of the pipelines used in ViewSynthesizer. Sources are pipeline components that generate data, filters are components that process data, and sinks are components that consume data. Components may have multiple inputs and outputs, each of which is represented by a pin. Output pins create data in a specific format, and input pins only accept data in specific formats. The formats are selected by the component that owns the pins.

<img src="https://ultravideo.fi/img/cithrus/pipeline-0.svg">

This is how the pipeline in the above figure could be constructed using the CiThruS2 pipeline module (note that some class names used in this example are slightly different from the ones in the code files):

```cpp
Pipeline* pipeline = new Pipeline(
    new ReadRgbdSensorSource(),
    new ScaffoldingParallelFilter(
        new ScaffoldingSequentialFilter(
            new ScaffoldingMulticaster<2>(),
            new ScaffoldingParallelFilter(
                new RgbToYuvFilter(frameWidth, frameHeight),
                new DepthToYuvFilter()),
            new JoinImagesFilter<2>(frameWidth, frameHeight),
            new EncodeHevcFilter(frameWidth, frameHeight * 2, ...)),
        new ScaffoldingPassthrough<1>()),
    new EmbedSeiFilter(...),
    new TransmitRtpSink(streamIpAddress, streamPort))));
```

You may notice that there are many extra components in this constructor with the Scaffolding prefix. These are needed to turn the pipeline into a hierarchical data structure that can be handled more easily by the module. Scaffolding components can be sources, filters, and sinks just like other pipeline components, but they do not process the data themselves and instead either pass existing data through or contain internal components which do the actual processing. The connections of the components are determined by their placement inside the scaffolding. The figure below shows the same pipeline but with the scaffolding visible:

<img src="https://ultravideo.fi/img/cithrus/pipeline-1.svg">

Notice that the indentation in the code snippet matches the layers in the above figure, and that the pipeline components are entered into the Pipeline constructor in topological order. These observations will hopefully help you understand how to write a pipeline constructor correctly. With complex pipelines, it may be the easiest to start with a drawing of the pipeline similar to the figures above, and then you can visually subdivide it into pieces to figure out where the scaffolding needs to go.

You can also create your own pipeline components. To do that, you must create a new class inheriting from either PipelineSource, PipelineSink or PipelineFilter. The template parameters of these base classes determine how many inputs and outputs the component has. The templates automatically instantiate the correct amount of input pins and output pins, so you do not have to do it manually. In the constructor of your component, you should specify what data formats your input pins expect and output pins will produce. Have a look at the numerous pre-existing components in Source/CiThruS/Pipeline/Components for examples on what your component implementation should look like. After you've created your new component class, you can add it to any pipeline similarly to the syntax used in ViewSynthesizer.cpp and VideoTransmitter.cpp.

After you have created a custom pipeline, you can create a menu for controlling it inside the simulation similarly to the Video Capture and View Synthesis menus. See [Main Menu](https://github.com/ultravideo/CiThruS2/wiki/Main-Menu) for information on how to do this.