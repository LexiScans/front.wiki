# Criterios de calidad — LexiScan

En el diseño de la arquitectura de **LexiScan** se definen los siguientes criterios de calidad fundamentales:

---

## 1. Seguridad
- Las **bases de datos** solo aceptarán peticiones desde el *pack* autorizado, restringido a su rango de IPs.  
- Los **microservicios** estarán aislados en una VPC privada y únicamente accesibles a través del **API Gateway**, que será el **único punto de entrada** al sistema.  
- El **API Gateway** estará desplegado en **AWS**, manejando todas las peticiones bajo protocolo **HTTPS (TLS 1.2+)**.  
- Los contratos pasarán por una **capa de limpieza de datos sensibles** antes de enviarlos a la inteligencia artificial, asegurando que ningún dato crítico quede expuesto.  
- Los **PDFs** serán recibidos y almacenados siempre en formato **cifrado** (en tránsito y en reposo).  
- Todo contenido que ingrese al sistema estará bajo **cifrado extremo a extremo** con llaves gestionadas en AWS KMS.  

---

## 2. Elasticidad
- Los servicios en **AWS** escalarán automáticamente (hacia arriba o hacia abajo) según la demanda de peticiones.  
- El clúster de **Azure (S2)** estará detrás de un **balanceador de cargas**, lo que permitirá distribuir el tráfico y soportar picos de uso.  
- El sistema está preparado para **alta disponibilidad**: si un EC2 falla, se reiniciará de inmediato o se levantará una nueva instancia para mantener la continuidad del servicio.  

---

## 3. Extensibilidad
- La arquitectura basada en **microservicios** permite agregar nuevas funcionalidades sin afectar los componentes ya existentes.  
- Nuevos módulos pueden integrarse fácilmente al ecosistema, gracias al desacoplamiento y al uso de un **API Network centralizado**.  
- El proyecto está diseñado para adaptarse y crecer de forma modular, manteniendo su mantenibilidad y escalabilidad.  
