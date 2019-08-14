## Overview ##

The toolset includes two two weight controller nodes for Autodesk Maya to control blend shape weights or weighted deformers for various effects.

Originally the plug-ins were part of the blend shape editor [SHAPES](http://www.braverabbit.com/shapes/). The open source release is intended to give people easier access to these nodes even without the editor.

### rampWeights ###
The ramp weights node gives fast access to splitting blend shape targets or weighted deformers along any axis.
The split can be controlled by a number of attributes defining the split width and position which even can be used for animation effects. Each ramp weights node allows for controlling any number of deformers. The resulting deformer weights can be inverted, either globally or individually per output. For advanced control it's possible to create a placement node or even use a custom control to refine the split.
When disconnecting the ramp weights node from a deformer or even deleting it you can choose between keeping the generated weights or discard them.
The ramp weights node also has a couple of presets to create centered or mirrored results which cater for a greater variety of effects.

[rampWeights in Vimeo](https://vimeo.com/311842397)

[rampWeights Attributes](https://github.com/IngoClemens/rampWeights/wiki/Attributes-Ramp-Weights)

### weightsServer ###
The weights server node can control deformer weights dynamically through influence objects, such as transforms, curves or meshes, or with any standard Maya shading network. The radius and strength of each influence can either be controlled globally or per influence. Furthermore the weight server node can act as a link between skin cluster weights and deformer weights.

[weightsServer on Vimeo](https://vimeo.com/256378129)

[weightsServer Attributes](https://github.com/IngoClemens/rampWeights/wiki/Attributes-Weights-Server)

## Important SHAPES Note ##
The rampWeights and weightsServer nodes are also part of the [SHAPES](http://www.braverabbit.com/shapes/) plug-in, our advanced blend shape editor for Maya. If you have the SHAPES Blend Shape Editor installed it's not necessary to download these newer versions of the plug-ins.
Please visit the page [SHAPES Information](https://github.com/IngoClemens/rampWeights/wiki/SHAPES-Information) in this Wiki.