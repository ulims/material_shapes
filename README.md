# Material New Shapes

A Flutter package for creating and morphing custom Material Design-style shapes with transformations and path conversion utilities for rendering.

[![Pub Version](https://img.shields.io/pub/v/material_new_shapes.svg)](https://pub.dev/packages/material_new_shapes)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

This package is the implementation of the [Material 3 Shapes][m3-shapes] in [Flutter][flutter], based on the original Android implementation available in [androidx.graphics.shapes][androidx.graphics.shapes] package.

## Features

- **Predefined Material Shapes**: Access to a comprehensive collection of Material Design shapes
- **Custom Polygon Creation**: Build your own rounded polygons with customizable vertices and corner rounding
- **Shape Morphing**: Smooth transitions between different shapes using the `Morph` class
- **Path Conversion**: Convert shapes to Flutter `Path` objects for rendering
- **Transformations**: Apply matrix transformations to shapes
- **Corner Rounding**: Flexible corner rounding with radius and smoothing controls

## Getting Started

Add this package to your `pubspec.yaml`:

```yaml
dependencies:
  material_new_shapes: ^1.0.0
```

Then import it in your Dart code:

```dart
import 'package:material_new_shapes/material_new_shapes.dart';
```

## Usage

### Predefined Material Shapes

The package comes with a variety of predefined Material Design shapes:

```dart
// Basic shapes
final circle = MaterialShapes.circle;
final square = MaterialShapes.square;
final triangle = MaterialShapes.triangle;

// Creative shapes
final heart = MaterialShapes.heart;
final star = MaterialShapes.verySunny;
final flower = MaterialShapes.flower;

// Many more available shapes:
// - arch, semiCircle, oval, pill
// - diamond, gem, pentagon
// - cookie4Sided, cookie6Sided, etc.
// - clover4Leaf, clover8Leaf
// - burst, softBurst, boom, softBoom
// - and many others!
```

### Custom Polygon Creation

Create your own rounded polygons:

```dart
// Create a pentagon with rounded corners
final pentagon = RoundedPolygon.fromVerticesNum(
  5, // number of vertices
  radius: 100,
  centerX: 150,
  centerY: 150,
  rounding: CornerRounding(radius: 0.3),
);

// Create from custom vertices
final customShape = RoundedPolygon.fromVertices(
  [0, 0, 100, 0, 50, 100], // x1, y1, x2, y2, x3, y3
  rounding: CornerRounding(radius: 0.2),
);

// Per-vertex rounding
final variableRounding = RoundedPolygon.fromVerticesNum(
  4,
  perVertexRounding: [
    CornerRounding(radius: 0.1),
    CornerRounding(radius: 0.5),
    CornerRounding(radius: 0.8),
    CornerRounding(radius: 0.2),
  ],
);
```

### Shape Morphing

Create smooth animations between shapes:

```dart
class AnimatedShapeWidget extends StatefulWidget {
  @override
  _AnimatedShapeWidgetState createState() => _AnimatedShapeWidgetState();
}

class _AnimatedShapeWidgetState extends State<AnimatedShapeWidget>
    with SingleTickerProviderStateMixin {
  late AnimationController _controller;
  late Morph _morph;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      duration: Duration(seconds: 2),
      vsync: this,
    );
    
    // Create a morph between circle and square
    _morph = Morph(MaterialShapes.circle, MaterialShapes.square);
    
    _controller.repeat(reverse: true);
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _controller,
      builder: (context, child) {
        return CustomPaint(
          painter: ShapePainter(_morph, _controller.value),
          size: Size(200, 200),
        );
      },
    );
  }
}

class ShapePainter extends CustomPainter {
  final Morph morph;
  final double progress;

  ShapePainter(this.morph, this.progress);

  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = Colors.blue
      ..style = PaintingStyle.fill;

    // Convert morph to path at current progress
    final path = morph.toPath(progress);
    
    // Scale and center the path
    final matrix = Matrix4.identity()
      ..scale(size.width, size.height)
      ..translate(0.5, 0.5);
    
    path.transform(matrix.storage);
    canvas.drawPath(path, paint);
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => true;
}
```

### Path Conversion

Convert shapes to Flutter paths for rendering:

```dart
// Convert a RoundedPolygon to a Path
final shape = MaterialShapes.heart;
final path = shape.toPath();

// Use in CustomPainter
class HeartPainter extends CustomPainter {
  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = Colors.red
      ..style = PaintingStyle.fill;
    
    final heartPath = MaterialShapes.heart.toPath();
    
    // Scale to fit the canvas
    final scaleMatrix = Matrix4.identity()
      ..scale(size.width, size.height);
    heartPath.transform(scaleMatrix.storage);
    
    canvas.drawPath(heartPath, paint);
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => false;
}
```

### Transformations

Apply transformations to shapes:

```dart
// Rotate a shape
final rotatedShape = MaterialShapes.square.transformed(
  (Matrix4.identity()..rotateZ(math.pi / 4)).asPointTransformer(),
);

// Scale and translate
final transformedShape = MaterialShapes.circle.transformed(
  (Matrix4.identity()
    ..scale(2.0, 1.0)
    ..translate(10.0, 5.0)).asPointTransformer(),
);

// Normalize after transformation (recommended)
final normalizedShape = transformedShape.normalized();
```

## API Reference

### Core Classes

- **`MaterialShapes`**: Static class containing predefined Material Design shapes
- **`RoundedPolygon`**: Main class for creating custom polygonal shapes
- **`Morph`**: Handles morphing/animation between two shapes
- **`CornerRounding`**: Defines corner rounding properties (radius, smoothing)
- **`Cubic`**: Represents cubic Bézier curves used internally

### Key Methods

- **`RoundedPolygon.fromVerticesNum()`**: Create polygon from vertex count
- **`RoundedPolygon.fromVertices()`**: Create polygon from vertex coordinates
- **`toPath()`**: Convert shape to Flutter Path
- **`transformed()`**: Apply matrix transformation
- **`normalized()`**: Normalize shape coordinates
- **`Morph.toPath(progress)`**: Get path at specific morph progress

## Example App

The package includes a comprehensive example app that demonstrates:

- All predefined Material shapes
- Animated morphing between shapes
- Interactive shape transformations
- Custom painting integration

Run the example:

```bash
cd example
flutter run
```

## Advanced Usage

### Custom Corner Rounding

```dart
final customRounding = CornerRounding(
  radius: 0.4,      // Rounding radius (0.0 to 1.0)
  smoothing: 0.6,   // Smoothing factor (0.0 to 1.0)
);

final shape = RoundedPolygon.fromVerticesNum(
  6,
  rounding: customRounding,
);
```

### Complex Morphing Sequences

```dart
class MultiMorphWidget extends StatefulWidget {
  @override
  _MultiMorphWidgetState createState() => _MultiMorphWidgetState();
}

class _MultiMorphWidgetState extends State<MultiMorphWidget>
    with TickerProviderStateMixin {
  late List<Morph> morphs;
  late AnimationController controller;
  int currentMorphIndex = 0;

  @override
  void initState() {
    super.initState();
    
    // Create a sequence of morphs
    morphs = [
      Morph(MaterialShapes.circle, MaterialShapes.square),
      Morph(MaterialShapes.square, MaterialShapes.triangle),
      Morph(MaterialShapes.triangle, MaterialShapes.heart),
      Morph(MaterialShapes.heart, MaterialShapes.circle),
    ];
    
    controller = AnimationController(
      duration: Duration(seconds: 1),
      vsync: this,
    );
    
    controller.addStatusListener((status) {
      if (status == AnimationStatus.completed) {
        setState(() {
          currentMorphIndex = (currentMorphIndex + 1) % morphs.length;
        });
        controller.reset();
        controller.forward();
      }
    });
    
    controller.forward();
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: controller,
      builder: (context, child) {
        return CustomPaint(
          painter: MorphPainter(morphs[currentMorphIndex], controller.value),
          size: Size(200, 200),
        );
      },
    );
  }
}
```

## Performance Considerations

- Use `RepaintBoundary` widgets when animating shapes to optimize repaints
- Consider caching `Path` objects for static shapes
- Use `normalized()` shapes for consistent transformations
- Prefer `RoundedPolygon.fromVerticesNum()` for regular polygons

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

This package is inspired by Material Design shape guidelines and provides Flutter developers with powerful tools for creating dynamic, beautiful shape-based UIs.

[flutter]: https://flutter.dev
[m3-shapes]: https://m3.material.io/styles/shape/overview-principles
[androidx.graphics.shapes]: https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:graphics/graphics-shapes/