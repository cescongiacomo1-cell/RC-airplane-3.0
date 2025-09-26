# RC-airplane-3.0
Un sito per apprendere il modellismo aeronautico
import React, { useState } from "react";

// Single-file React component for a small learning site about building RC airplanes. // Uses Tailwind utility classes (no imports required in canvas preview environment). // Default export is a complete page with internal 'routing' via state.

const courses = [ { id: "beginner", title: "Principiante: Aereo in Balsa (Foam + Balsa)", duration: "2–4 ore", level: "Principiante", summary: "Un primo progetto semplice: struttura in balsa, motore brushed, controllo a 2 canali.", lessons: [ "Introduzione e sicurezza", "Strumenti e materiali", "Taglio e incollaggio della fusoliera", "Assemblaggio ali e impennaggi", "Elettronica: motore, ESC, servo", "Bilanciamento e primo volo di prova" ] }, { id: "intermediate", title: "Intermedio: Trainer con carrello e flap", duration: "5–10 ore", level: "Intermedio", summary: "Progetto con più controllo: flaps, carrello di atterraggio e sistema di alimentazione brushless.", lessons: [ "Progettazione aerodinamica", "Selezione motore e propulsione", "Installazione flaps e carrello", "Radio setup: mixing e fail-safe", "Test su pista e trimming" ] }, { id: "advanced", title: "Avanzato: 3D Acrobatico e modifica FPV", duration: "10+ ore", level: "Avanzato", summary: "Aerei ad alte prestazioni, strutture rinforzate, monte per videocamera FPV e ottimizzazione velocità/maniabilità.", lessons: [ "Materiali compositi e rinforzi", "Progettazione centro di massa a regimi estremi", "FPV: regolamenti, montaggio e antenna", "Sicurezza di volo in acrobazia", "Tune avanzato dei controlli" ] } ];

const plans = [ { id: "simple-wing", title: "Piano: Ala Rettangolare - PDF scaricabile", description: "Disegni di taglio per ali rettangolari facili da costruire", difficulty: "Facile" }, { id: "folding-trainer", title: "Piano: Trainer Richiudibile", description: "Struttura con attacchi rapidi per viaggio e trasporto", difficulty: "Intermedio" } ];

export default function App() { const [route, setRoute] = useState("home"); const [selectedCourse, setSelectedCourse] = useState(null);

function openCourse(id) { const c = courses.find((x) => x.id === id); setSelectedCourse(c || null); setRoute("course"); }

return ( <div className="min-h-screen bg-slate-50 text-slate-900"> <header className="bg-white shadow-sm sticky top-0 z-30"> <div className="max-w-6xl mx-auto px-4 py-4 flex items-center justify-between"> <div className="flex items-center gap-3"> <div className="h-10 w-10 rounded-md bg-gradient-to-br from-sky-500 to-indigo-600 flex items-center justify-center text-white font-bold">RC</div> <div> <h1 className="text-lg font-semibold">Impara RC - Costruisci Aerei Radiocomandati</h1> <p className="text-xs text-slate-500">Tutorial passo-passo, piani scaricabili e community</p> </div> </div>

<nav className="flex items-center gap-3">
        <button onClick={() => setRoute("home")} className="text-sm hover:underline">Home</button>
        <button onClick={() => setRoute("courses")} className="text-sm hover:underline">Corsi</button>
        <button onClick={() => setRoute("plans")} className="text-sm hover:underline">Piani</button>
        <button onClick={() => setRoute("safety")} className="text-sm hover:underline">Sicurezza</button>
        <button onClick={() => setRoute("community")} className="text-sm font-medium px-3 py-1 rounded-md border">Community</button>
      </nav>
    </div>
  </header>

  <main className="max-w-6xl mx-auto px-4 py-8">
    {route === "home" && (
      <section className="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div className="md:col-span-2 bg-white p-6 rounded-2xl shadow">
          <h2 className="text-2xl font-bold mb-2">Costruisci il tuo primo aereo: guida completa</h2>
          <p className="text-slate-600 mb-4">
            Questa piattaforma ti guida dal primo taglio della balsa al primo decollo. Troverai guide step-by-step, video, piani scaricabili
            e checklist di sicurezza. Scegli il livello che fa per te.
          </p>

          <div className="grid grid-cols-1 sm:grid-cols-3 gap-4">
            {courses.map((c) => (
              <article key={c.id} className="border rounded-lg p-4">
                <h3 className="font-semibold">{c.title}</h3>
                <p className="text-xs text-slate-500">{c.level} • {c.duration}</p>
                <p className="text-sm mt-2 text-slate-700">{c.summary}</p>
                <div className="mt-3 flex gap-2">
                  <button onClick={() => openCourse(c.id)} className="text-sm px-3 py-1 rounded bg-sky-600 text-white">Apri corso</button>
                  <button onClick={() => setRoute('plans')} className="text-sm px-3 py-1 rounded border">Vedi piani</button>
                </div>
              </article>
            ))}
          </div>

        </div>

        <aside className="bg-white p-6 rounded-2xl shadow">
          <h4 className="font-semibold">Inizia qui</h4>
          <ol className="mt-3 list-decimal list-inside text-slate-700">
            <li>Leggi le regole di sicurezza locali e nazionali</li>
            <li>Scegli il progetto adatto al tuo livello</li>
            <li>Prepara gli strumenti (colle, taglierino, pinze, saldatore)</li>
            <li>Segui il corso passo-passo</li>
          </ol>

          <div className="mt-4">
            <h5 className="font-medium">Materiale consigliato</h5>
            <ul className="text-sm text-slate-700 mt-2">
              <li>- Balsa 3-6 mm</li>
              <li>- Fogli di depron/foam</li>
              <li>- Microservi 9g, ESC, motore brushless</li>
              <li>- Radiocomando 2.4GHz (min. 4 canali)</li>
            </ul>
          </div>
        </aside>
      </section>
    )}

    {route === "courses" && (
      <section>
        <h2 className="text-xl font-bold mb-4">Corsi disponibili</h2>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
          {courses.map((c) => (
            <div key={c.id} className="bg-white p-4 rounded-xl shadow">
              <h3 className="font-semibold">{c.title}</h3>
              <p className="text-xs text-slate-500">{c.level} • {c.duration}</p>
              <p className="mt-2 text-slate-700">{c.summary}</p>
              <div className="mt-3 flex gap-2">
                <button onClick={() => openCourse(c.id)} className="px-3 py-1 rounded bg-indigo-600 text-white text-sm">Apri</button>
                <button onClick={() => alert('Scaricamento piano demo (placeholder)')} className="px-3 py-1 rounded border text-sm">Scarica piano</button>
              </div>
            </div>
          ))}
        </div>
      </section>
    )}

    {route === "course" && selectedCourse && (
      <section className="bg-white p-6 rounded-2xl shadow">
        <button className="text-sm text-slate-500 mb-4" onClick={() => setRoute('courses')}>← Torna ai corsi</button>
        <h2 className="text-2xl font-bold">{selectedCourse.title}</h2>
        <p className="text-slate-600 mt-1">{selectedCourse.level} • {selectedCourse.duration}</p>
        <p className="mt-4 text-slate-700">{selectedCourse.summary}</p>

        <div className="mt-6">
          <h4 className="font-semibold">Lezioni</h4>
          <ol className="list-decimal list-inside mt-3 text-slate-700">
            {selectedCourse.lessons.map((l, idx) => (
              <li key={idx} className="py-1">{l}</li>
            ))}
          </ol>
        </div>

        <div className="mt-6 flex gap-3">
          <button className="px-4 py-2 rounded bg-sky-600 text-white">Inizia lezioni</button>
          <button className="px-4 py-2 rounded border">Scarica lista materiali</button>
        </div>
      </section>
    )}

    {route === "plans" && (
      <section>
        <h2 className="text-xl font-bold mb-4">Piani di costruzione</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
          {plans.map((p) => (
            <div key={p.id} className="bg-white p-4 rounded-lg shadow">
              <h3 className="font-semibold">{p.title}</h3>
              <p className="text-sm text-slate-600">{p.description}</p>
              <p className="text-xs text-slate-500 mt-2">Difficoltà: {p.difficulty}</p>
              <div className="mt-3">
                <button onClick={() => alert('Scaricamento PDF di esempio (placeholder)')} className="px-3 py-1 rounded bg-indigo-600 text-white text-sm">Scarica</button>
              </div>
            </div>
          ))}
        </div>
      </section>
    )}

    {route === 'safety' && (
      <section className="bg-white p-6 rounded-2xl shadow">
        <h2 className="text-xl font-bold">Sicurezza e norme</h2>
        <p className="mt-2 text-slate-700">Prima di volare: controlla sempre le norme locali sul volo in aree pubbliche e rispetta le regole ENAC / FAA locali. Alcuni punti chiave:</p>
        <ul className="mt-3 list-disc list-inside text-slate-700">
          <li>Vola in aree designate e lontano da persone/strade</li>
          <li>Verifica stato batteria e connessioni prima di ogni volo</li>
          <li>Non volare sopra zone affollate o vicino a aeroporti</li>
          <li>Usa fail-safe sul radiocomando</li>
        </ul>
      </section>
    )}

    {route === 'community' && (
      <section>
        <h2 className="text-xl font-bold">Community</h2>
        <p className="text-slate-600 mt-2">Forum di scambio, gallerie costruzioni e incontri di volo. Vuoi integrare un forum o una chat live?</p>

        <div className="mt-4 grid grid-cols-1 md:grid-cols-2 gap-4">
          <div className="bg-white p-4 rounded shadow">
            <h4 className="font-semibold">Eventi locali</h4>
            <p className="text-sm text-slate-600 mt-2">Calendario eventi e giornate di prova (placeholder per integrazione con Google Calendar / Event API).</p>
          </div>

          <div className="bg-white p-4 rounded shadow">
            <h4 className="font-semibold">Galleria</h4>
            <p className="text-sm text-slate-600 mt-2">Carica foto del tuo modello e ricevi feedback dalla community.</p>
          </div>
        </div>
      </section>
    )}

  </main>

  <footer className="bg-white border-t mt-8">
    <div className="max-w-6xl mx-auto px-4 py-6 flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
      <div>
        <p className="font-semibold">Impara RC</p>
        <p className="text-xs text-slate-500">Progetti, piani scaricabili e guida pratica per appassionati</p>
      </div>
      <div className="text-sm text-slate-600">© {new Date().getFullYear()} Impara RC • Built with ❤️</div>
    </div>
  </footer>
</div>

); }

