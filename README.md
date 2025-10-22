# 💡 Actividad de Evaluación – Tema 1: Convirtiendo Medidas

### 📚 Módulo: Desarrollo de Interfaces  

---

## 🎯 Objetivo
Desarrollar una aplicación en Java que permita convertir pulgadas a centímetros, aplicando los conocimientos del **Tema 1**:  
- Diseño de interfaces con componentes gráficos.  
- Personalización de propiedades visuales.  
- Manejo de eventos y validaciones.  
- Análisis y mejora del código generado.  

---

## 🛠️ Desarrollo del proyecto

Este proyecto se elaboró **de forma progresiva en las Actividades 1 y 2 del Tema 1**, integrando desde el principio las funcionalidades que más adelante se pedían en la **actividad de evaluación final**.  
La intención fue **ir más allá del ejemplo básico propuesto**, aplicando mejoras visuales y estructurales desde el inicio.

Se desarrolló el proyecto en **IntelliJ IDEA**, simulando el uso de herramientas visuales como **WindowBuilder**, pero construyendo manualmente la interfaz para entender la estructura del código y el funcionamiento de los eventos.

---

## 🧱 Estructura del programa

El programa cuenta con dos métodos principales:
- `crearVentana()` → se encarga de la interfaz gráfica.  
- `convertir()` → realiza la lógica de cálculo y gestiona los eventos.

### Componentes utilizados:
- `JLabel` → etiqueta de texto.  
- `JTextField` → campo de entrada del usuario.  
- `JButton` → botón con evento de acción.  
- `JOptionPane` → cuadro de diálogo para mostrar resultados y errores.

---

## ⚙️ Funcionamiento
1. El usuario introduce un valor en pulgadas.  
2. Al pulsar el botón **Convertir**, se calcula el equivalente en centímetros.  
3. Si el campo está vacío o el valor no es numérico, se muestra un mensaje de error con `JOptionPane`.  
4. Se muestran mensajes claros, con tipografía y colores personalizados para mejorar la experiencia.

---

## 🎨 Personalización visual

- **Uso de colores RGB** (`new Color(220,240,255)`) para crear fondos suaves.  
- **Fuentes personalizadas** (`new Font("Verdana", Font.BOLD, 14)`) para mejorar la legibilidad.  
- **Márgenes internos y bordes** con `BorderFactory.createEmptyBorder()`.  
- **Estructura limpia** usando `JPanel` como contenedor central.  

Estas modificaciones mejoran la usabilidad y la coherencia visual del diseño.

---

## 🧠 Conceptos aplicados del Tema 1
- Creación de **ventanas** (`JFrame`) como contenedor principal.  
- Manejo de **eventos de acción** con `ActionListener`.  
- Separación de la **lógica** y la **interfaz**.  
- Validación de entradas de usuario.  
- Análisis y modificación del código generado.  
- Mejora de la **usabilidad y accesibilidad** de la interfaz.  

---

## 🧩 Conclusión

Aunque el ejercicio se pedía al final del tema, el proyecto se desarrolló **de forma anticipada** durante las primeras actividades, integrando todas las competencias desde el principio.
El programa se puede ver en los repositorios de las Actividades 1 y 2.

---

## 👨‍💻 Autor
**Santiago Lafuente Hernández**  
2º DAM – Desarrollo de Interfaces  
