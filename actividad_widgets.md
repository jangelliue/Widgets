# Investigación y Práctica de Widgets en Flutter

* **Estudiante:** Jose Anibal Angel Lopez

* **Curso:** Programación Móvil

* **Fecha:** 28 de noviembre de 2026

## Introducción

El desarrollo de interfaces de usuario en **Flutter** se basa en la composición de *widgets*, los cuales describen cómo debe verse su vista dada su configuración y estado actual. Para esta actividad, se han seleccionado tres widgets nativos de Material Design que no han sido utilizados previamente por otros compañeros, abarcando categorías de navegación/modales, animaciones de transición y selección moderna de opciones:

1. **`BottomSheet` (vía `showModalBottomSheet`)**

2. **`Hero`**

3. **`SegmentedButton`**

## 1. `BottomSheet` (`showModalBottomSheet`)

### Descripción Teórica

Un `BottomSheet` es una superficie que se desliza hacia arriba desde la parte inferior de la pantalla para revelar más contenido o acciones contextuales al usuario. En Flutter, la forma más común de implementarlo es mediante la función `showModalBottomSheet`, la cual bloquea la interacción con el resto de la aplicación hasta que el usuario descarta el panel (deslizando hacia abajo, tocando fuera del área o seleccionando una opción).

### Propiedades Principales

* **`context` (`BuildContext`):** El contexto de construcción necesario para localizar el `Navigator` sobre el cual se mostrará el modal.

* **`builder` (`WidgetBuilder`):** Función que construye y retorna el árbol de widgets que se mostrará dentro del panel inferior.

* **`shape` (`ShapeBorder?`):** Define la forma del borde del contenedor (comúnmente usado con `RoundedRectangleBorder` para redondear las esquinas superiores).

* **`isScrollControlled` (`bool`):** Si es `true`, permite que el panel ocupe más de la mitad de la pantalla, ideal cuando contiene formularios o listas extensas.

### Ejemplo de Código Ejecutable (Dart/Flutter)

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: BottomSheetDemo()));

class BottomSheetDemo extends StatelessWidget {
  const BottomSheetDemo({super.key});

  void _mostrarOpciones(BuildContext context) {
    showModalBottomSheet(
      context: context,
      shape: const RoundedRectangleBorder(
        borderRadius: BorderRadius.vertical(top: Radius.circular(20)),
      ),
      builder: (BuildContext context) {
        return Padding(
          padding: const EdgeInsets.all(16.0),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              const Text(
                'Opciones del Archivo',
                style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
              ),
              const Divider(),
              ListTile(
                leading: const Icon(Icons.share, color: Colors.blue),
                title: const Text('Compartir enlace'),
                onTap: () => Navigator.pop(context),
              ),
              ListTile(
                leading: const Icon(Icons.download, color: Colors.green),
                title: const Text('Descargar documento'),
                onTap: () => Navigator.pop(context),
              ),
            ],
          ),
        );
      },
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Ejemplo BottomSheet')),
      body: Center(
        child: ElevatedButton.icon(
          onPressed: () => _mostrarOpciones(context),
          icon: const Icon(Icons.menu_open),
          label: const Text('Abrir Panel Inferior'),
        ),
      ),
    );
  }
}
```

## 2. `Hero`

### Descripción Teórica

El widget `Hero` permite crear animaciones de transición fluidas (conocidas como *Shared Element Transitions*) entre dos pantallas o rutas diferentes. Cuando un usuario navega de una pantalla A a una pantalla B, Flutter detecta si existen widgets `Hero` en ambas pantallas que compartan exactamente el mismo identificador (`tag`). Si coinciden, Flutter anima automáticamente el tamaño y la posición del widget desde su origen hasta su destino.

### Propiedades Principales

* **`tag` (`Object`):** Identificador único (usualmente un `String`) que vincula el widget de origen con el widget de destino. Debe ser idéntico en ambas rutas y único dentro de una misma pantalla.

* **`child` (`Widget`):** El widget visual que será animado durante la transición (por ejemplo, una imagen, un ícono o una tarjeta).

* **`createRectTween` (`CreateRectTween?`):** Permite personalizar la curva o trayectoria rectangular que sigue el widget mientras vuela de una pantalla a otra.

### Ejemplo de Código Ejecutable (Dart/Flutter)

```dart
import 'package:flutter/material.dart';

void main() => runApp(const MaterialApp(home: PantallaOrigen()));

class PantallaOrigen extends StatelessWidget {
  const PantallaOrigen({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Pantalla Principal - Hero')),
      body: Center(
        child: GestureDetector(
          onTap: () {
            Navigator.push(
              context,
              MaterialPageRoute(builder: (_) => const PantallaDetalle()),
            );
          },
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Hero(
                tag: 'avatar-usuario',
                child: Container(
                  width: 80,
                  height: 80,
                  decoration: const BoxDecoration(
                    color: Colors.indigo,
                    shape: BoxShape.circle,
                  ),
                  child: const Icon(Icons.rocket_launch, color: Colors.white, size: 40),
                ),
              ),
              const SizedBox(height: 12),
              const Text('Toca el ícono para expandir'),
            ],
          ),
        ),
      ),
    );
  }
}

class PantallaDetalle extends StatelessWidget {
  const PantallaDetalle({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Detalle - Hero')),
      body: Center(
        child: Hero(
          tag: 'avatar-usuario',
          child: Container(
            width: 220,
            height: 220,
            decoration: BoxDecoration(
              color: Colors.indigo,
              borderRadius: BorderRadius.circular(24),
            ),
            child: const Icon(Icons.rocket_launch, color: Colors.white, size: 110),
          ),
        ),
      ),
    );
  }
}
```

## 3. `SegmentedButton`

### Descripción Teórica

Introducido con las especificaciones de **Material 3**, `SegmentedButton` es un componente de control que permite a los usuarios seleccionar una o múltiples opciones de un conjunto compacto y horizontal de botones mutuamente relacionados. Reemplaza al antiguo `ToggleButtons`, ofreciendo una estética moderna, animaciones de estado integradas y soporte nativo para íconos de verificación al seleccionar elementos.

### Propiedades Principales

* **`segments` (`List<ButtonSegment<T>>`):** Lista de opciones disponibles. Cada `ButtonSegment` recibe un `value`, una etiqueta (`label`) y opcionalmente un `icon`.

* **`selected` (`Set<T>`):** Conjunto (`Set`) que contiene los valores actualmente seleccionados.

* **`onSelectionChanged` (`void Function(Set<T>)?`):** *Callback* que se ejecuta cada vez que el usuario toca un segmento, recibiendo el nuevo conjunto de elementos seleccionados para actualizar el estado.

* **`multiSelectionEnabled` (`bool`):** Por defecto es `false` (selección única). Si se establece en `true`, permite seleccionar múltiples segmentos simultáneamente.

### Ejemplo de Código Ejecutable (Dart/Flutter)

```dart
import 'package:flutter/material.dart';

void main() => runApp(
      MaterialApp(
        theme: ThemeData(useMaterial3: true, colorSchemeSeed: Colors.teal),
        home: const SegmentedButtonDemo(),
      ),
    );

enum VistaCalendario { dia, semana, mes }

class SegmentedButtonDemo extends StatefulWidget {
  const SegmentedButtonDemo({super.key});

  @override
  State<SegmentedButtonDemo> createState() => _SegmentedButtonDemoState();
}

class _SegmentedButtonDemoState extends State<SegmentedButtonDemo> {
  VistaCalendario _vistaActual = VistaCalendario.semana;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Ejemplo SegmentedButton')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            SegmentedButton<VistaCalendario>(
              segments: const <ButtonSegment<VistaCalendario>>[
                ButtonSegment<VistaCalendario>(
                  value: VistaCalendario.dia,
                  label: Text('Día'),
                  icon: Icon(Icons.calendar_view_day),
                ),
                ButtonSegment<VistaCalendario>(
                  value: VistaCalendario.semana,
                  label: Text('Semana'),
                  icon: Icon(Icons.calendar_view_week),
                ),
                ButtonSegment<VistaCalendario>(
                  value: VistaCalendario.mes,
                  label: Text('Mes'),
                  icon: Icon(Icons.calendar_month),
                ),
              ],
              selected: <VistaCalendario>{_vistaActual},
              onSelectionChanged: (Set<VistaCalendario> nuevaSeleccion) {
                setState(() {
                  _vistaActual = nuevaSeleccion.first;
                });
              },
            ),
            const SizedBox(height: 24),
            Text(
              'Vista seleccionada: ${_vistaActual.name.toUpperCase()}',
              style: const TextStyle(fontSize: 16, fontWeight: FontWeight.w500),
            ),
          ],
        ),
      ),
    );
  }
}
```

## Referencias Bibliográficas

* Flutter Dev. (2026). *showModalBottomSheet function - material library - Dart API*. Recuperado de: https://api.flutter.dev/flutter/material/showModalBottomSheet.html

* Flutter Dev. (2026). *Hero class - widgets library - Dart API*. Recuperado de: https://api.flutter.dev/flutter/widgets/Hero-class.html

* Flutter Dev. (2026). *SegmentedButton class - material library - Dart API*. Recuperado de: https://api.flutter.dev/flutter/material/SegmentedButton-class.html
