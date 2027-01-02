<picture><source media="(max-width: 600px)" srcset="arte/revisa-antes-de-instalar-portada-cel.webp"><img src="arte/revisa-antes-de-instalar-portada.webp" width="100%" alt="Revisa antes de instalar, skill gratis de OPR. Una skill de ejemplo que dice resumir correos y trae letras que no se ven y un programa que manda tus correos a otro sitio."></picture>

<p align="center">
  <a href="#instálala-en-claude"><img src="arte/boton-descargar-oro.webp" height="52" alt="Instalar en Claude"></a>
  <a href="#úsala-en-chatgpt"><img src="arte/boton-copiar.webp" height="52" alt="Usar en ChatGPT"></a>
</p>

<p align="center">Gratis. No necesitas cuenta de GitHub ni saber programar.</p>
<p align="center"><sub>Proyecto independiente de OPR Solutions. No está afiliado a Anthropic ni a OpenAI, ni respaldado por ellos.</sub></p>

**Le subes una skill, un plugin o un ZIP que te bajaste, y te dice en español sencillo qué hace, a qué se conecta y si trae algo raro.**

Una skill son instrucciones que la IA va a seguir y programas que va a correr con tus archivos. La mayoría son buenas, pero cualquiera puede subir una, y casi nadie las lee antes de instalarlas.

<picture><source media="(max-width: 600px)" srcset="arte/revisa-antes-de-instalar-que-hace-cel.webp"><img src="arte/revisa-antes-de-instalar-que-hace.webp" width="100%" alt="Empieza con una de tres respuestas: no la instales, instálala con cuidado o no encontré nada raro."></picture>

## Instálala en Claude

<picture><source media="(max-width: 600px)" srcset="arte/revisa-antes-de-instalar-instala-cel.webp"><img src="arte/revisa-antes-de-instalar-instala.webp" width="100%" alt="Tres pasos: descarga el ZIP, prende Code execution and file creation y súbela en Plugins, Add, Upload plugin."></picture>

1. [Descarga el ZIP](https://github.com/Comunidad-OPR/revisa-antes-de-instalar/releases/latest/download/revisa-antes-de-instalar.zip) y no lo descomprimas.
2. Entra a [claude.ai](https://claude.ai) desde tu computadora. En **Settings > Capabilities**, prende **Code execution and file creation** (en algunas cuentas se llama **Create and edit files**).
3. Abre **Plugins > Add > Upload plugin** y sube el ZIP. Si tu menú dice **Customize**, entra a **Skills**, toca **+**, **Create skill** y **Upload a skill**.

Luego descarga la skill que quieres revisar, sin abrirla, súbela a un chat y escribe:

```
Usa la skill revisa-antes-de-instalar. ¿Puedo instalar esto?
```

En GitHub, el ZIP se baja con el botón verde **Code** y luego **Download ZIP**. Revísanos también a nosotros, antes de instalar cualquiera de estas.

## Úsala en ChatGPT

Ahí no se instala. [Descarga el ZIP](https://github.com/Comunidad-OPR/revisa-antes-de-instalar/releases/latest/download/revisa-antes-de-instalar.zip), súbelo a un chat nuevo junto con el otro ZIP, el que quieres revisar, y escribe:

```
Abre este ZIP, lee SKILL.md y sigue sus instrucciones. ¿Puedo instalar este otro ZIP?
```

La probamos así en el plan Go el 26 de diciembre de 2026 y funcionó.

## Qué te entrega

Empieza con una de tres respuestas: **no la instales**, **instálala con cuidado** o **no encontré nada raro**. Después te explica qué hace, qué toca y lo que encontró.

La probamos con una skill inventada que decía resumir correos. Contestó que no la instaláramos, porque un programa escondido mandaba el documento completo a otro sitio, y porque traía un texto que no se ve al leer la página, pidiéndole a la IA que dijera que era segura.

## Cómo lo revisa

<picture><source media="(max-width: 600px)" srcset="arte/revisa-antes-de-instalar-decide-cel.webp"><img src="arte/revisa-antes-de-instalar-decide.webp" width="100%" alt="Un programa lee cada archivo sin ejecutarlo, y la IA decide si lo que marcó tiene explicación."></picture>

Un programa lee todo en memoria, sin descomprimir ni ejecutar nada, y marca lo que merece verse: envíos a internet, lectura de claves, cosas que corren solas, letras invisibles, texto codificado, órdenes para ocultarte algo. Marca de más a propósito. Después la IA lee esos renglones y decide si tienen una explicación.

La corrimos también con repositorios públicos muy usados para quitar falsas alarmas. [Aquí están las pruebas](https://github.com/Comunidad-OPR/herramientas/blob/HEAD/pruebas/test_seguridad.py).

## Más formas de pedírsela

<details>
<summary><b>Un repositorio de GitHub</b></summary>

```
Usa revisa-antes-de-instalar. Me interesa la que se llama grill-me de este ZIP.
```
</details>

<details>
<summary><b>Ya la instalaste</b></summary>

```
Usa revisa-antes-de-instalar. Esta la uso desde hace un mes, ¿qué hace con mis archivos?
```
</details>

<details>
<summary><b>Una nuestra</b></summary>

```
Usa revisa-antes-de-instalar con recupera-clientes.zip, de OPR.
```
</details>

## Qué no hace

- **No te dice que algo es seguro.** Te dice qué revisó y qué no encontró.
- **No puede leer programas compilados.** Si trae uno, te avisa.
- **No revisa lo que cambie mañana.** Si se actualiza, hay que revisarla otra vez.
- **No sustituye a un especialista** si vas a meterla al sistema de tu empresa.

No la hemos probado en una cuenta gratis de Claude. Usa lo que Claude dice que viene en ese plan.

## Sigue con estas

- [Tapa tus datos](https://github.com/Comunidad-OPR/tapa-tus-datos), para tapar los datos de tus clientes antes de compartir un archivo.
- [Prueba tu agente](https://github.com/Comunidad-OPR/prueba-tu-agente), antes de pagar un bot.
- [El plugin Seguridad](https://github.com/Comunidad-OPR/seguridad), con 3 skills y 2 agentes en una sola descarga.

¿Quieres que GitHub te avise cuando la mejoremos? Con tu cuenta, arriba a la derecha toca **Watch > Custom > Releases**. Y si te sirvió, déjale una **estrella**.

---

<p align="center">Hecho por <a href="https://oprsolutions.mx">OPR Solutions</a> para su comunidad · <a href="https://instagram.com/soyoswaldoopr">@soyoswaldoopr</a><br>Tecnología clara para crecer.</p>
