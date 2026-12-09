# Cambios de 2026 (rama `update-2026`)

El curso se grabó entre noviembre de 2025 y enero de 2026. En diciembre de 2026 lo hemos vuelto a montar desde cero, tal y como lo haría un alumno que empieza hoy, para ver qué se ha roto. Aquí está lo que cambia en esta rama y **por qué**. La regla ha sido tocar lo mínimo: los vídeos no se regraban, así que el código tiene que seguir pareciéndose a lo que ves en pantalla.

Los repositorios de la Semana 3 y la Semana 4 (`joanby/cyber` y `joanby/alex`) tienen su propia rama `update-2026` con su propio `CAMBIOS-2026.md`.

## Versiones con las que se ha verificado

| Qué | Versión |
|---|---|
| Node.js / npm | 24.11.1 / 11.7.0 |
| `create-next-app` | 15.5.6 (la del curso) |
| Next.js / React | 15.5.29 / 19.1.10 |
| `@clerk/nextjs` | 6.39.11 |
| Tailwind CSS / `@tailwindcss/typography` | 4.3.5 / 0.5.20 |
| `react-datepicker` | 9.1.0 |
| Imágenes de Lambda | `public.ecr.aws/lambda/python:3.12` (3.12.13) y `:3.13` (3.13.18) |
| uv | 0.9.14 |
| `finale` (desde `uv.lock`) | `bedrock-agentcore` 0.1.3, `bedrock-agentcore-starter-toolkit` 0.1.10, `strands-agents` 1.8.0 |

## 1. Semana 1, Días 2 y 3: Clerk ya no se instala sobre el proyecto del curso

**Qué pasaba.** `npx create-next-app@15.5.6` crea el proyecto con React 19.1.0. Clerk publicó después su versión 7 (Core 3), y tanto la 7 como la última 6 exigen React `~19.1.4` o superior, el parche de seguridad de React de diciembre de 2025. Resultado: `npm install @clerk/nextjs` falla con `ERESOLVE unable to resolve dependency tree`. Y aunque lo fuerces, Clerk 7 ya no tiene `SignedIn`, `SignedOut` ni `Protect`, que son justo los componentes del curso: el código compila, pero al pintar la página lanza `Clerk: <SignedOut> is not available in @clerk/nextjs Core 3`, y `npm run build` se detiene al prerenderizar `/`.

**Qué cambia.**
- `week1/day2.md`: tras crear el proyecto, una línea más: `npm install next@15.5.29 react@19.1.10 react-dom@19.1.10`. Sube Next.js y React a sus parches de seguridad dentro de la misma versión (sin ella, `npm audit` marcaba además una vulnerabilidad crítica en Next.js 15.5.6).
- `week1/day3.md`: `npm install @clerk/nextjs@6` en lugar de `npm install @clerk/nextjs`.
- `week1/day3.part2.md`: el consejo «comprueba que `@clerk/nextjs` esté actualizado» pasa a «en la versión 6».

**Cómo se ha comprobado.** Proyecto nuevo con `create-next-app@15.5.6`, la línea del Día 2, todos los `npm install` de los Días 2 a 4, y las páginas finales del Día 4 copiadas de `day4.md`. `npm run build` termina sin errores (con claves de Clerk de prueba falsas). Con Clerk 7, el mismo build compila y se detiene al prerenderizar `/` con ese error.

## 2. Semana 1, Día 2: el plugin de tipografía de Tailwind 4

**Qué pasaba.** El proyecto usa Tailwind CSS 4, que no tiene `tailwind.config.js`. Si lo creas como decía la guía, Tailwind 4 lo ignora y la clase `prose` no hace nada: el informe sale sin formato.

**Qué cambia.** `week1/day2.md`: el plugin se declara en `styles/globals.css`, debajo de `@import "tailwindcss";`, con `@plugin "@tailwindcss/typography";`.

**Cómo se ha comprobado.** Con `tailwind.config.js` el CSS generado tiene 0 reglas `.prose`; con `@plugin`, 415.

## 3. Semana 2, Día 2: la Lambda en Python 3.12 y las dependencias en 3.13

**Qué pasaba.** La guía mandaba crear la Lambda con runtime Python 3.12, pero `deploy.py` empaqueta las dependencias con la imagen de Lambda de Python 3.13. Las librerías compiladas (como `pydantic_core`) salen para 3.13 y no se importan en 3.12. En el vídeo se usa 3.13 en los dos sitios.

**Qué cambia.** `week2/day2.md`: runtime **Python 3.13**, y el comentario del script que hablaba de 3.12.

**Cómo se ha comprobado.** La rueda `_pydantic_core.cpython-313-x86_64-linux-gnu.so` se importa en la imagen oficial de Lambda 3.13 y falla (`ImportError`) en la de 3.12.

## 4. App Runner y el AgentCore Starter Toolkit: avisos

- **App Runner ya no admite clientes nuevos.** `week1/day5.md` lleva al principio un aviso con el anuncio oficial de AWS y la alternativa que recomienda (Amazon ECS Express Mode). No hemos migrado el Día 5: el vídeo es de App Runner y quien ya tenía App Runner puede seguir usándolo.
- **El AgentCore Starter Toolkit está deprecado.** `finale/README.md` lleva un aviso con el enlace al repositorio oficial, que recomienda el nuevo AgentCore CLI. `uv sync` sigue instalando la versión fijada en `uv.lock` (0.1.10), la del vídeo, y sus comandos `configure`, `launch` e `invoke` siguen ahí.

## 5. Enlaces rotos

- `week1/day3.md`: el arreglo de Artur P apuntaba a `arturp_jwt_token_fix_notes.md`, que no existe; ahora apunta a `community_contributions/jwt_token_60s_fix.md`.
- `week2/day3.md`: `aws.amazon.com/cost-management/` (404) → `aws.amazon.com/aws-cost-management/`.
- `week2/day5.md`: la guía de buenas prácticas de Terraform (404) → `developer.hashicorp.com/terraform/cloud-docs/recommended-practices`.

Se comprobaron con `curl` todos los enlaces del repositorio. Los que no dan 200 son ejemplos (`TU-API-ID…`), raíces de APIs o paneles que piden sesión (Vercel, Clerk).

## 6. Restos de la versión original y erratas

- `README.md`: quitada la línea de la cuenta de X del autor original y «Ed intentará ayudar» pasa a «Juan Gabriel intentará ayudar». Los créditos al curso original y la licencia MIT se quedan tal cual.
- `week1/day5.md`: «como sugiere Ed» → «como se sugiere en el curso».
- `week1/day1.part2.md`: quitada una pregunta que se había colado al final del texto («¿Quieres que te prepare la traducción completa…?»).
- `week1/day2.md`: «Inovación» → «Innovación», «neegocio» → «negocio» (en el código de la página).

## Lo que puede verse distinto al vídeo

- En el Día 2 hay una línea de `npm install` más, y en el Día 3 el comando de Clerk lleva `@6`.
- En el Día 2, el plugin de tipografía se añade en `styles/globals.css` y no en `tailwind.config.js`.
- En la Semana 2, la Lambda se crea con Python 3.13 (en el vídeo ya era así).

## Lo que no se ha ejecutado

- Nada que necesite cuenta o claves: Vercel, Clerk de verdad, OpenAI, AWS (App Runner, ECR, Lambda, Bedrock, Terraform `apply`) ni AgentCore.
- El despliegue del Día 1 con `vercel.json` (`builds` + `@vercel/python`) no se ha probado: hace falta una cuenta de Vercel.
- Los avisos de App Runner y del toolkit no se han probado contra AWS: solo se ha leído la documentación oficial.
- Los notebooks de `guides/` no se han ejecutado.

## Lo que sigue roto o pendiente

- **App Runner** no funciona en cuentas nuevas de AWS. El Día 5 sigue explicando App Runner; con cuenta nueva hay que usar ECS Express Mode por tu cuenta.
- `npm audit` sigue avisando de vulnerabilidades moderadas y altas en dependencias de Next.js 15.5 (`postcss`, `sharp`). No impiden seguir el curso; quitarlas exige pasar a Next.js 16.
- `gpt-5-nano` figura como obsoleto en la documentación de OpenAI, sin fecha de retirada. El código lo sigue usando.
- Los IDs de Bedrock de `week2/day4.md` siguen sin prefijo de región (`amazon.nova-lite-v1:0`); en el vídeo se cambian a `eu.…`. No lo hemos tocado porque no hemos podido comprobar qué región usa la Lambda.
- Los workflows de GitHub Actions de la Semana 2 usan acciones `@v4`/`@v5` y Node 20, que ya no tiene soporte. No se han ejecutado.
