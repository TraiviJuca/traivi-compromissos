# traivi-compromissos

Sínteses dos compromissos de mudança, publicadas em https://resultados.traivi.com/<cliente>/<encontro>/

- Cada síntese é `public/<cliente>/<encontro>/index.html`. Slug do encontro: `encontro-<n>-<nome>` em programa com vários encontros, `encontro-<nome>` em encontro único. O Cloudflare publica sozinho a cada push na `main` (Worker `traivi-compromissos`, ~1 min).
- Logos dos clientes ficam em `public/assets/logos/<cliente>.png` e são referenciados como `/assets/logos/<cliente>.png`.
- `templates/sintese-referencia.html` é o modelo visual de referência (Pernod, encontro 1), com blocos opcionais comentados para detrator suspeito.
- Nunca sobrescrever uma síntese publicada: se a pasta já existir, criar `<encontro>-v2`.
- Atenção: `compromissos.traivi.com` é a ferramenta de pesquisas (outro servidor). Este site é só `resultados.traivi.com`.
