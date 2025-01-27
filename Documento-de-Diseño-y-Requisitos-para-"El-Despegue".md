### **Documento de Diseño y Requisitos para "El Despegue"**

---

#### **1. Información Básica del Proyecto**
- **Nombre del juego**: El Despegue.  
- **Plataforma**: PC y Android.  
- **Género**: Infinite scroller vertical.  
- **Público objetivo**: Jugadores casuales.  
- **Duración estimada del juego**: 5 minutos.  

---

#### **2. Descripción General del Juego**
- **Concepto**:  
  El jugador controla una nave espacial que debe esquivar asteroides y recolectar power ups mientras avanza por un campo estelar. El objetivo es sobrevivir el mayor tiempo posible y llegar a destino para salvar a la base espacial Orion-7.  
- **Historia**:  
  Somos pilotos de la compañía **Stellar Cargo** y debemos llevar un reactor de plasma de emergencia a la base **Orion-7**, que está en peligro debido a una tormenta solar. Una lluvia de meteoritos hará que la misión sea extremadamente peligrosa.  
- **Objetivo principal**:  
  Esquivar asteroides, recolectar power ups y sobrevivir hasta llegar a destino.  
- **Mecánicas principales**:  
  - Movimiento horizontal de la nave.  
  - Colisiones con asteroides (daño) y power ups (beneficios).  

---

#### **3. Requisitos Funcionales**
- **Jugabilidad**:  
  - Controles: Flechas izquierda/derecha (PC) y touch/giroscopio (móvil).  
  - Interacciones clave: Colisiones con asteroides y power ups.  
- **Niveles**:  
  - Un solo nivel con aumento progresivo de dificultad.  
- **IA**:  
  - No hay NPCs ni enemigos.  
- **Interfaz de Usuario (UI)**:  
  - Menús: Inicio, pausa y opciones.  
  - HUD: Puntaje, power ups activos y barra de vida.  

---

#### **4. Requisitos No Funcionales**
- **Rendimiento**:  
  - No hay requisitos específicos de FPS o dispositivos.  
- **Arte y Sonido**:  
  - Estilo gráfico: Cartoon con líneas gruesas y colores vibrantes.  
  - Música y sonidos: Heavy metal enérgico y efectos de sonido estridentes.  
- **Escalabilidad**:  
  - Posibilidad de añadir skins, nuevos niveles y power ups en el futuro.  

---

#### **5. Diseño de Niveles**
- **Estructura de niveles**:  
  - Un solo nivel con fondo de campo estelar, galaxias y nubes de colores.  
  - Asteroides que aparecen desde la parte superior con rotaciones aleatorias.  
  - Power ups que brillan y destellan para llamar la atención.  
- **Flujo del juego**:  
  - La dificultad aumenta con el tiempo (más asteroides y mayor velocidad).  
  - No hay checkpoints.  

---

#### **6. Assets y Recursos**
- **Gráficos**:  
  - Nave, asteroides, power ups, fondos y elementos de UI.  
- **Sonidos**:  
  - Música heavy metal y efectos de sonido (motor, explosiones, recolección de power ups).  
- **Animaciones**:  
  - Movimiento de la nave, rotación de asteroides, destellos de power ups.  
- **Herramientas externas**:  
  - Software de diseño gráfico (Photoshop, Illustrator).  
  - Software de sonido (Audacity, FL Studio).  
  - Plugins de Unity para partículas y animaciones.  

---

#### **7. Cronograma y Entregables**
- **Fases del proyecto**:  
  1. Diseño y planificación (Semana 1-2).  
  2. Desarrollo del prototipo (Semana 3-5).  
  3. Creación de assets y sonidos (Semana 6-8).  
  4. Desarrollo de features avanzados (Semana 9-10).  
  5. Pruebas y depuración (Semana 11-12).  
  6. Lanzamiento y postproducción (Semana 13-14).  
- **Fechas clave**:  
  - Prototipo jugable: Semana 5.  
  - Juego con todas las mecánicas: Semana 10.  
  - Versión beta: Semana 12.  
  - Lanzamiento oficial: Semana 14.  

---

#### **8. Pruebas y Validación**
- **Casos de prueba**:  
  - Movimiento de la nave, generación de asteroides, colisiones, power ups, UI, dificultad progresiva y finalización del juego.  
- **Proceso de validación**:  
  - Pruebas internas, pruebas externas con jugadores casuales, optimización y lanzamiento controlado.  

---

### **Notas Finales**
- Este documento servirá como guía para el desarrollo del juego y podrá actualizarse según sea necesario.  
- Se recomienda mantener una comunicación constante entre el equipo para asegurar que el proyecto avance según lo planeado.  

