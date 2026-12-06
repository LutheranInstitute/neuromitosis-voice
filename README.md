---
title: "🗣️"
emoji: "🗣️"
colorFrom: green
colorTo: gray
sdk: static
app_file: index.html
short_description: "Neuromitosis · La voz para Unicode"
---

# 🗣️

**Neuromitosis**, la voz para Unicode y la voz de casa de PLÆYR.

Esta primera demo incluye dos audiciones sintéticas en español: una
identificación de estación y la escena de radio y pantalla independientes.
Pulsa ▶️ para escuchar. Nada se reproduce automáticamente.

- `index.html`: reproductor estático accesible.
- `assets/`: audio prerenderizado con Tiny Voca LATAM Rust/WASM y el perfil Neuromitosis.
- `voice.json`: manifiesto del perfil y de las pistas, con huellas SHA-256.

El perfil Neuromitosis usa la voz sintética M2. No se incluyen grabaciones de
referencia, muestras de voz humana, pesos ni credenciales. La escena es una
demostración narrada, no una transmisión real ni un sintonizador conectado.

Motor base: [LutheranInstitute/tiny-voca-latam](https://github.com/LutheranInstitute/tiny-voca-latam).
El agente propone. La voz narra. La persona decide.
