# Quiero Licitar para ChatGPT y Claude

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-drnicom-quiero-licitar-conector-2e59e414/badge.svg)](https://www.tensorblock.co/mcp/servers/github-drnicom-quiero-licitar-conector-2e59e414)

Conector oficial de [Quiero Licitar](https://quierolicitar.com), el buscador de licitaciones públicas de España. Pregunta en tu asistente y él consulta la plataforma en ese momento.

> Búscame licitaciones de software en Andalucía de menos de 100.000 € y prepárame los criterios de solvencia.

[English version](README.en.md)

## Qué hace

| Herramienta | Para qué |
|---|---|
| `search_tenders` | Buscar licitaciones abiertas por texto, sector, comunidad autónoma, importe y plazo |
| `get_tender` | Ver la ficha: importes, plazos, criterios, lotes y documentos |
| `get_solvency_requirements` | Consultar la solvencia, la clasificación y las garantías de 1 a 10 licitaciones |
| `get_matching_tenders` | Ver las que mejor encajan con el perfil de tu empresa |
| `analyze_tender_documents` | Pedir a LicIA, la IA de Quiero Licitar, que lea el pliego |

Cada licitación llega con su enlace y con la fuente oficial. Lo que sale de un análisis con IA va marcado.

## Qué necesitas

Una cuenta de Quiero Licitar que incluya el conector. En [quierolicitar.com/conectar](https://quierolicitar.com/conectar) está explicado quién puede usarlo.

## Instalar

La dirección del servidor es `https://quierolicitar.com/mcp`. Usa OAuth: entras con tu cuenta y aceptas el permiso.

**Claude Code**, con la habilidad incluida:

```
/plugin marketplace add DrNicoM/quiero-licitar-conector
/plugin install quiero-licitar@quiero-licitar
```

O solo el servidor:

```
claude mcp add --transport http quiero-licitar https://quierolicitar.com/mcp
```

**Codex**:

```
codex mcp add quiero-licitar --url https://quierolicitar.com/mcp
codex mcp login quiero-licitar
```

**Claude y ChatGPT**: los pasos están en [quierolicitar.com/conectar](https://quierolicitar.com/conectar).

## Límites y privacidad

- 300 consultas cada 24 horas, de las que 100 pueden ser búsquedas. Hasta 40 análisis nuevos en ese plazo, dentro de tu cupo.
- El conector no recibe tu conversación, solo la consulta que hace el asistente. El texto de las búsquedas no se guarda en tu cuenta y solo queda unos días en los registros técnicos.
- No presenta ofertas ni cambia nada en tu cuenta.
- Puedes desconectarlo en Ajustes, pestaña Cuenta.

[Política de privacidad](https://quierolicitar.com/privacidad) y [soporte](https://quierolicitar.com/contacto).

## Licencia

Los ficheros de este repositorio tienen licencia [MIT](LICENSE). El servicio y sus datos se rigen por las [condiciones de Quiero Licitar](https://quierolicitar.com/condiciones).
