---
name: react-rules
description: Crear proyectos React con TypeScript y desarrollar o modificar componentes, hooks, estado, formularios y lógica de UI en React siguiendo las convenciones de este proyecto.
---

# Reglas para React

Aplica estas reglas al crear una aplicación o componente React y al agregar o modificar componentes, hooks, estado, formularios o lógica de UI en React. Respeta la arquitectura existente cuando trabajes en un proyecto ya creado.

## Proyecto y dependencias

- En proyectos nuevos, crea una estructura React con TypeScript (`.ts` y `.tsx`), separando componentes, hooks, stores, esquemas y acceso a la API según se necesiten. Usa TypeScript en lugar de JavaScript.
- Consulta [la página de React en npm](https://www.npmjs.com/package/react) antes de elegir la versión. Usa la versión estable disponible de React que sea 19.2.8 o superior y una versión compatible de `react-dom`; evita versiones canary o experimentales salvo petición explícita.
- Usa Tailwind CSS para los estilos.
- El frontend consume exclusivamente la API REST. En Next.js con TypeScript, implementa la lógica de negocio y el acceso a datos mediante la API REST; no uses Server Actions para esas tareas.

## Estado, datos y formularios

- Para estado global, usa Zustand y define estado y acciones en un store creado con `create()`.
- Valida los datos con esquemas Zod, por ejemplo `z.object` y `z.string`, y ejecuta `parse` o `safeParse` según el manejo de errores requerido.
- En formularios React, integra los esquemas Zod con React Hook Form.
- Si varios componentes obtienen o reutilizan datos de una API y necesitan caché y refetch automático, usa TanStack Query (React Query) o SWR.
- No mutes directamente el estado; crea nuevas copias de objetos y arrays al actualizarlo.

## Componentes y hooks

- Mantén los componentes pequeños, simples y con una sola responsabilidad. Extrae lógica reutilizable en custom hooks, como `useAuth` o `useFetch`, cuando mejore la claridad.
- Comparte lógica entre eventos mediante funciones reutilizables o hooks. Ejecuta en event handlers la lógica causada por interacciones del usuario.
- Comunica cambios al padre mediante callbacks por props, llamados desde el componente hijo cuando ocurre el cambio.
- No llames hooks dentro de bucles, condicionales ni funciones anidadas. Mantén puros los componentes y hooks; evita efectos secundarios durante el render.
- Usa `useMemo` para cachear cálculos costosos cuando aporte una mejora real.

## Effects y estado derivado

- Usa `useEffect` solo para sincronizar con sistemas externos, como una API, el DOM o una librería. Mantén cada effect simple y con dependencias claras.
- Calcula durante el render o en handlers los valores derivados de props o estado; no uses `useEffect` para esa lógica.
- Para reiniciar o ajustar estado, usa una `key`, deriva el valor de props o actualízalo en eventos, según corresponda.
