<p align="center">
  <img src="https://raw.githubusercontent.com/juanmasvc-source/agente-preautorizacion-medica/main/assets/logo.svg" alt="Logo del Agente de preautorización médica" width="160" />
</p>

<h1 align="center">Agente de preautorización médica</h1>

<p align="center"><b>Un auditor con IA que revisa en segundos si una cirugía está cubierta por la póliza del paciente y deja el dictamen listo en Notion.</b></p>

<p align="center">Reto de preselección del <b>HackIAthon de Viamática</b></p>

<p align="center">
  <img src="https://raw.githubusercontent.com/juanmasvc-source/agente-preautorizacion-medica/main/assets/flujo.png" alt="Flujo: formulario de Tally, registro en Notion, auditoría con Gemini y dictamen en Notion" width="860" />
</p>

## Para qué sirve

- **El paciente o la clínica llena un formulario** con su nombre, su póliza y su informe médico en PDF.
- **La solicitud queda registrada** en Notion como "Pendiente", con los enlaces a los documentos.
- **Gemini actúa como auditor médico**: revisa la cobertura del procedimiento y el tiempo de carencia, y detecta documentos falsos o ilegibles.
- **El dictamen vuelve a Notion** con una de tres decisiones y su justificación: preaprobado, rechazado o documentos faltantes.

Todo corre solo, sin código propio: el escenario de Make se activa apenas llega la respuesta del formulario.

## Con qué está hecho

| Parte | Herramienta |
|---|---|
| Formulario | [Tally](https://tally.so) |
| Orquestación | [Make](https://www.make.com), activado por webhook |
| IA | Google Gemini Flash, con instrucciones de auditoría médica y filtros contra respuestas inventadas |
| Base de datos | Notion |

## Cómo replicarlo

1. En Make, crea un escenario nuevo e importa `Integration Tally.blueprint.json`.
2. Conecta tus cuentas de Tally, Notion y Google Gemini.
3. En Notion, crea una base de datos con las columnas de nombre del paciente, póliza, informe médico, estado y dictamen, y elígela en los dos pasos de Notion.
4. Activa el escenario y envía una respuesta de prueba en tu formulario de Tally.
