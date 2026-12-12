# diagnostic.ar

Sistema de diagnóstico asistido de enfermedades genéticas poco frecuentes basado en el fenotipo clínico. A partir de una historia clínica en español, la plataforma extrae los síntomas en formato HPO, ordena los genes candidatos con el modelo GenPhenia v4 y hace preguntas para afinar el resultado.

Trabajo Profesional de Ingeniería en Informática, Facultad de Ingeniería de la Universidad de Buenos Aires: «Diagnóstico de Enfermedades Genéticas Poco Frecuentes mediante Deep Learning». Defendido el 10/12/2026.

## Demo

Un caso publicado de síndrome de Sotos (Becerra Páez y otros, Archivos Argentinos de Pediatría, 2026) cargado en la plataforma: la extracción de síntomas desde el relato clínico, la lista de genes con NSD1 en primer lugar, las preguntas para afinarla y el resumen para llevar a la consulta.

https://github.com/user-attachments/assets/cc381855-27fd-4f49-a3be-6ca493b336ad

## Integrantes

- Mateo Alvarez ([MateAlv](https://github.com/MateAlv))
- Mariano Brizuela López ([MarBL00126](https://github.com/MarBL00126))
- Gonzalo Manuel Bustamante ([GMBUST-FIUBA](https://github.com/GMBUST-FIUBA))
- Lucía Lourengo Caridade ([LuLourengo](https://github.com/LuLourengo))

Director: Ing. Damián Martinelli.
Orientador: Dr. Marcelo Adrián Martí, Laboratorio de Bioinformática del Departamento de Química Biológica, Facultad de Ciencias Exactas y Naturales de la UBA.

## Repositorios

| Módulo | Repositorio | Qué contiene |
|---|---|---|
| Plataforma web | [diagnosticar-plataforma](https://github.com/DiagnosticarFiuba/diagnosticar-plataforma) | Frontend, backend, base de datos, integración y despliegue continuos, y la copia en AWS con Terraform. Es una copia pública del repositorio de trabajo. |
| Servicios de la API | [diagnostic.ar-api](https://github.com/DiagnosticarFiuba/diagnostic.ar-api) | La entrada al extractor, con la autenticación y los topes de gasto, el servicio que corre el modelo en CPU y el empaquetado del mecanismo de repreguntas. |
| Extractor de síntomas | [spanish-symptoms-recognizer](https://github.com/DiagnosticarFiuba/spanish-symptoms-recognizer) | El desarrollo del extractor, que lleva los síntomas de un texto en español a términos HPO, con sus experimentos y resultados. |
| Mecanismo de repreguntas | [diagnosticar-question-agent](https://github.com/DiagnosticarFiuba/diagnosticar-question-agent) | El prototipo y la versión definitiva. |
| Modelo | [diagnostic.ar-model](https://github.com/DiagnosticarFiuba/diagnostic.ar-model) | El código de GenPhenia. La versión que usa la plataforma está publicada como [model-v4.0.0](https://github.com/MateAlv/diagnostic.ar-model/releases/tag/model-v4.0.0). |
| Perfiles de genes | [diagnostic.ar-gene-profiles](https://github.com/DiagnosticarFiuba/diagnostic.ar-gene-profiles) | La construcción reproducible de la base de 5.228 genes en español, publicada como [db-v1.0.0](https://github.com/MateAlv/diagnostic.ar-gene-profiles/releases/tag/db-v1.0.0). |
| Reentrenamiento y evaluación | [diagnostic.ar-training](https://github.com/DiagnosticarFiuba/diagnostic.ar-training) | Los experimentos de las cuatro fases, el protocolo de evaluación con particiones selladas y la bitácora del trabajo. |
| Simulador de pacientes | [rare-disease-simulator](https://github.com/DiagnosticarFiuba/rare-disease-simulator) | Genera pacientes sintéticos con sexo, edad y síntomas ausentes. |

Cada repositorio de la organización es una copia del original de su autor, que figura debajo del nombre del repositorio. Las versiones publicadas están en los originales.

El punto de partida fue GenPhenia v3.0, de Gianlucca Colangelo ([gianluccacolangelo/GraPhens](https://github.com/gianluccacolangelo/GraPhens)).
