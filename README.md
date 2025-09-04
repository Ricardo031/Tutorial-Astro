## Clonar este proyecto

Ahora vamos a clonar este proyecto usando:

```powershell
npm create astro@latest -- --template Ricardo031/Tutorial-Astro
```
Si quieres le hacemos un alias. En fin, esta template recuerda que va a tener todo instalado como Tailwind y con su configuración, así que será más fácil usarlo.

⚠️ Recordar: El comando se debe hacer en cmd ya que al parecer en PowerShell las -- las toma como operadores especiales, lo que estaría dando error al crearlo.
Así que se debe poner de esta forma:

**Poner el template entre comillas:**
```powershell
npm create astro@latest my-proyecto -- --template "Ricardo031/Tutorial-Astro"
```

** Escapar los guiones dobles (a veces ayuda)**
```powershell
npm create astro@latest my-proyecto "--" --template Ricardo031/Tutorial-Astro
```
👉 O simplemente usar el cmd y listo.

**Dependencias**
Tailwind 4
