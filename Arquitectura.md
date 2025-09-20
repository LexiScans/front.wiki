# LexiScan — Arquitectura

**Resumen:**  
LexiScan es una aplicación móvil que analiza contratos (foto por cámara o PDF subido). La arquitectura está basada en microservicios desplegados en AWS. El flujo principal toma el documento -> extracción de texto -> limpieza y redacción (PII) -> explicación/traducción mediante Azure OpenAI -> respuesta enriquecida para el usuario. Los microservicios clave son:

- **TranscriptService**: extrae texto de PDFs/imagenes (OCR).
- **CleanService**: normaliza, detecta y anonimiza datos sensibles (PII).
- **EncryptService**: cifra/descifra documentos y metadatos antes de almacenarlos.
- **UserService**: gestión de usuarios, roles y preferencias.
- **PaymentService**: gestión de cobros y suscripciones.

Además hay una capa de integración hacia **Azure OpenAI** (3 instancias detrás de un balanceador de carga) para generar la explicación/guía interpretativa del contrato.

---

## Visión general del flujo (alto nivel)

1. El usuario sube un PDF o toma una foto desde la app móvil.  
2. El archivo se sube a **Amazon S3** (bucket privado, cifrado por defecto).  
3. Un evento (S3 -> SNS/SQS) notifica al **TranscriptService**.  
4. **TranscriptService**: usa AWS Textract (u otro OCR) para extraer texto y lo publica en el **API Network** o cola.  
5. **CleanService**: recibe texto plano, aplica normalización, detección y enmascaramiento de PII, produce una `cleaned_transcript`.  
6. **EncryptService**: cifra el `cleaned_transcript` con claves de AWS KMS y lo guarda en S3 o en la base de datos según el caso.  
7. **TranscriptService**/Orquestador envía el `cleaned_transcript` al **Load Balancer de Azure OpenAI** (con 3 réplicas).  
8. Azure OpenAI devuelve la explicación/guía en lenguaje natural.  
9. Resultado se encripta (EncryptService) y se guarda; una notificación (push / websocket) al cliente indica que el informe está listo.  
10. **PaymentService** valida acceso (si es premium) y registra transacciones en la DB.  

---

## Almacenamiento

- **S3**: documentos originales, versiones procesadas y assets.  
- **RDS (Postgres)**: metadata, usuarios, transacciones.  
- **MongoDb**: caching de resultados rápidos, short-lived sessions.  
- **Elasticache (Redis)**: locks y rate-limiting, sesiones.  

---

## CI/CD y despliegue

- Repositorios: GitHub.  
- Pipelines: GitHub Actions.  
- Build: construcción de jar.  
- Deploy: CloudFormation.  

