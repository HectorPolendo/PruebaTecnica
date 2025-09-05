# PruebaTecnica

## Contexto
Inicialmente la idea era implementar la aplicación utilizando Google Maps junto con el servicio de Places API para autocompletar direcciones y generar rutas.
Durante el proceso de integración se presentó un inconveniente con la configuración de facturación en Google Cloud: el sistema no aceptaba mis métodos de pago a pesar de probar con distintas cuentas. Ante esto, y para poder avanzar con la prueba técnica, decidí optar por una alternativa que ofreciera funcionalidades similares.

## Decisión de usar Mapbox
Debido a lo anterior, decidí migrar la implementación a **Mapbox**, una plataforma que también permite trabajar con mapas.  
Aunque la idea original era permitir rutas ingresadas por texto mediante autocompletado, el tiempo se me terminaba y tuve que abortar esa funcionalidad agregando los marcadores manualmente en el mapa.

## Características implementadas
- Uso de **Mapbox Maps SDK** para Android.  
- Selección de hasta **5 puntos** en el mapa.  
- Uso del **Mapbox Optimization API** para calcular la ruta más corta.  
- Marcadores personalizados:
  - Al añadir puntos se muestran con un ícono vectorial.  
  - Al iniciar el recorrido estos se reemplazan por círculos numerados en orden.
- Botón de "Mi ubicación" para recentrar la cámara en el usuario.  
- Botón de acción que alterna entre **"Empezar recorrido"** y **"Reiniciar"**

## Validación
Para asegurarme de que el enrutado funcionara correctamente:  
- Realicé múltiples casos de prueba seleccionando puntos en distintas ubicaciones.  
- Traté de forzar errores con rutas cercanas en distancia.  
- Comparé los resultados con **Google Maps en mi celular** para validar que las rutas fueran razonables y consistentes.

## Conclusión
Aunque el resultado no fue exactamente el esperado (la idea original era permitir rutas por texto con autocompletado), se logró una aplicación funcional que:  
- Permite seleccionar puntos en un mapa.  
- Calcula rutas óptimas.  
- Muestra un flujo claro y visual para el usuario.
