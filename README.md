# Umesh Kumawat · Night flight

My portfolio, built as one scroll-driven night flight in 3D. You take off from Jaipur, fly past each stop in my career, and land at a portrait of me made of points of light.

**Live:** [umesh-kumawat.netlify.app](https://umesh-kumawat.netlify.app)

## What's on the flight

- **Take-off:** a dotted globe with Jaipur glowing on it, and flight routes leaving from it.
- **Journey:** six waypoints, one small dotted planet per career stop, from my first role in 2020 to Three Stallions today.
- **Systems:** 14 systems I have built, each drawn as a live diagram. Data packets travel between people, apps, the core engine, data stores and outside services. Each one lists what I built, the result and the stack.
- **Instruments:** every skill on a rotating sphere. Pick a group (Frontend, Backend, AWS and more) and its skills light up and turn toward you.
- **Boarding passes:** my certifications as boarding passes, and my degree as a passport stamp.
- **Arrival:** a portrait made of particles, with ways to reach me.

A flight HUD (altitude, heading and position) follows you the whole way.

## Works on every screen

- Phones and tablets get a stacked layout: the 3D scene on top, the story below.
- Laptops and monitors get a side-by-side layout.
- Above 1080p, text and dots scale up, so a 4K screen looks like a 1080p one, only sharper.
- Short screens (a phone held sideways) get a compact version.
- Respects reduced-motion settings, and stays readable if WebGL is unavailable.

## Tech

- [Three.js](https://threejs.org) with custom point shaders for the globe, planets, diagrams, skill sphere and portrait
- Plain HTML, CSS and JavaScript in a single page, with no framework
- [Vite](https://vite.dev) for the dev server and build
- [Netlify](https://www.netlify.com) for hosting

## Run it locally

```bash
npm install
npm run dev
```

Build for production with `npm run build`. The output goes to `dist/`, which Netlify publishes.
