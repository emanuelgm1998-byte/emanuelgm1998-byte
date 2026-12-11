# Elige el punto de partida adecuado

[English](SOLUTIONS.md) · [Portafolio](README.es.md) · [Ficha de proyecto](PROJECT-BRIEF.es.md)

Empieza por el problema de negocio. Cada proyecto tiene un alcance diferente: un paquete de arquitectura, un candidato de ingeniería y un preview local son entregables distintos.

| Tu prioridad | Empieza aquí | Qué puedes evaluar hoy |
| --- | --- | --- |
| Establecer red, identidad y auditoría | [Secure Cloud Foundation](https://github.com/emanuelgm1998-byte/aws-secure-cloud-foundation) | Base regional Terraform, perfiles y validación local; quedan hallazgos de seguridad y aceptación real. |
| Estandarizar verificaciones y entregas de software | [DevSecOps Platform](https://github.com/emanuelgm1998-byte/aws-devsecops-platform) | CLI configurable, controles locales y workflows reutilizables; entrega alojada y firma requieren aceptación. |
| Ejecutar tu aplicación en contenedores en AWS | [Container Platform](https://github.com/emanuelgm1998-byte/aws-container-platform) | Infraestructura ECS Fargate y configuración de servicios; incorporación de la aplicación y despliegue real requieren validación. |
| Definir un producto serverless con aislamiento de clientes | [Serverless SaaS Architecture](https://github.com/emanuelgm1998-byte/aws-serverless-saas-platform) | Arquitectura, diagramas y contratos; aplicación y recursos Terraform sin implementar. |
| Revisar hallazgos de seguridad y decisiones de respuesta | [Cloud Security & CSPM](https://github.com/emanuelgm1998-byte/aws-cloud-security-platform) | Hallazgos, cobertura y remediación simulada locales; quedan operación real y verificación completa con scanners. |
| Evaluar el costo de un cambio en Terraform | [Intelligent FinOps](https://github.com/emanuelgm1998-byte/aws-intelligent-finops) | Análisis local, supuestos de costos aportados y propuestas HCL aisladas; quedan catálogos completos e integraciones cloud. |
| Evaluar ventas con consentimiento y revisión humana | [AI Business Automation](https://github.com/emanuelgm1998-byte/aws-ai-business-automation) | Preview v0.2 del Sales Kit con revisión y entrega simulada; los kits ampliados no forman parte de esa versión. |

## Ruta práctica de evaluación

1. **Elige un flujo.** Describe entrada, resultado esperado y persona responsable de aceptarlo.
2. **Revisa la evidencia.** Consulta el estado de entrega y el informe de validación antes de considerar una capacidad verificada.
3. **Ejecuta la evaluación local documentada.** Usa datos sintéticos o autorizados. Registra el resultado y los requisitos no soportados.
4. **Define la integración.** Acuerda recursos del cliente, identidad, costos, ingeniería pendiente y criterios de aceptación.

Combinar proyectos requiere una decisión de integración. DevSecOps aborda la entrega; Container Platform, la ejecución de aplicaciones; Secure Cloud Foundation, la base regional de la cuenta. IAM, redes y estado compartidos necesitan propietarios explícitos. El portafolio no entrega una suite integrada automáticamente para producción.

## Qué pedir en una propuesta

Una revisión de arquitectura debe identificar decisiones y trabajo de implementación. Un piloto debe especificar un flujo medible y su evidencia de aceptación. Una implementación debe definir integración, pruebas de recuperación y transferencia operativa. Soporte, licencia, disponibilidad y costos externos requieren condiciones explícitas.

[Prepara una ficha de proyecto](PROJECT-BRIEF.es.md) o [contacta a Emanuel Gonzalez Michea](https://www.linkedin.com/in/emanuel-gonzalez-michea/).
