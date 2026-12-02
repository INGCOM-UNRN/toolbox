# Manual Docente — Python y Comunes (`INGCOM-UNRN`)

## Instalación del entorno docente

```bash
uv tool install git+https://github.com/INGCOM-UNRN/mother
mother --org python instalar --perfil docente
```

## Auditoría del manifiesto

```bash
mother --manifiesto ecosistema.toml listar --todo
mother --manifiesto ecosistema.toml auditar
```
