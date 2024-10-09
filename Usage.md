# Overview of Important Classes

## Splat
The 'Splat' class is an abstraction of a gaussian splat. It is a wrapper around [Luma AI's WebGL Library](https://lumalabs.ai/luma-web-library). The wrapper extends the core functionality of this library while also providing access to its features.

### Properties
The splat class has a set of properties that can be set and adjusted to let the user customize the scene to their liking. Properties must be set after instantiation of the Splat.

`let splat_sample = new Splat("https://SplatURIGoesHere.com");`

`splat_sample.position = new Vector3(10, -3, 2);`

#### Position
`Vector3 position` sets the origin point of the splat.

#### Rotation
`Vector3 rotation` sets the rotation of the splat.

#### RGBA
`Vector4 rgba` sets the global colour tint of the splat.

#### Opacity
`number opacity` sets the global alpha/transparency value of the splat.

#### Bounding Box
`Box3 boundingBox` the dimensions of this box denote the size of the splat. Can be used to crop and constrain the space.

#### Scene Fog

#### backgrndColor

## Splat Queue

## Splat Action