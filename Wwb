import { motion } from "framer-motion";

export default function WonPuttFoundationWebsite() { return ( <div className="min-h-screen bg-white text-gray-900">

{/* HERO */}
  <section className="relative bg-green-950 text-white py-24 px-6 overflow-hidden">
    <div className="absolute inset-0 opacity-30 bg-[url('https://images.unsplash.com/photo-1592919505780-303950717480')] bg-cover bg-center" />
    <div className="relative max-w-6xl mx-auto text-center">
      <motion.h1
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.8 }}
        className="text-5xl md:text-6xl font-bold mb-6"
      >
        The Won Putt Foundation
      </motion.h1>

      <motion.p
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ delay: 0.2, duration: 0.8 }}
        className="text-xl max-w-3xl mx-auto mb-8"
      >
        Building pathways to golf, education, and opportunity for middle school, junior high, and high school students across Louisiana.
      </motion.p>

      <div className="flex justify-center gap-4">
        <a href="#mission" className="bg-white text-green-900 px-6 py-3 rounded-2xl font-semibold">
          Our Mission
        </a>
        <a href="#donate" className="border border-white px-6 py-3 rounded-2xl font-semibold">
          Donate
        </a>
      </div>
    </div>
  </section>

  {/* MISSION */}
  <section id="mission" className="py-20 px-6 bg-gray-50">
    <div className="max-w-5xl mx-auto text-center">
      <h2 className="text-4xl font-bold mb-6">Our Mission</h2>
      <p className="text-lg leading-8">
        The Won Putt Foundation expands access to golf through school-based programs, putting greens, coach mentorship, and youth development initiatives. We focus on discipline, character, and scholarship pathways through the game of golf.
      </p>
    </div>
  </section>

  {/* PROGRAMS */}
  <section className="py-20 px-6">
    <div className="max-w-6xl mx-auto">
      <h2 className="text-4xl font-bold text-center mb-12">Programs</h2>

      <div className="grid md:grid-cols-3 gap-8">
        {[
          { title: "Putting Greens", desc: "On-campus short-game facilities for daily student development." },
          { title: "Coach Mentorship", desc: "Professional guidance for school golf coaches." },
          { title: "Career Pathways", desc: "Exposure to agronomy, turf management, and golf careers." }
        ].map((item, i) => (
          <div key={i} className="rounded-3xl shadow-xl p-8 border hover:shadow-2xl transition">
            <h3 className="text-2xl font-bold text-green-800 mb-3">{item.title}</h3>
            <p>{item.desc}</p>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* IMPACT */}
  <section className="bg-green-50 py-20 px-6">
    <div className="max-w-6xl mx-auto text-center">
      <h2 className="text-4xl font-bold mb-10">Proven Development Impact</h2>

      <div className="grid md:grid-cols-4 gap-6">
        <div className="bg-white p-6 rounded-2xl shadow">4× State Championships</div>
        <div className="bg-white p-6 rounded-2xl shadow">Short Game Focus</div>
        <div className="bg-white p-6 rounded-2xl shadow">Scholarship Pathways</div>
        <div className="bg-white p-6 rounded-2xl shadow">Career Exposure</div>
      </div>
    </div>
  </section>

  {/* GALLERY */}
  <section className="py-20 px-6">
    <div className="max-w-6xl mx-auto text-center">
      <h2 className="text-4xl font-bold mb-10">Program Impact</h2>

      <div className="grid md:grid-cols-3 gap-6">
        <img className="rounded-2xl shadow" src="https://images.unsplash.com/photo-1600679472829-3044539ce8ed" />
        <img className="rounded-2xl shadow" src="https://images.unsplash.com/photo-1535131749006-b7f58c99034b" />
        <img className="rounded-2xl shadow" src="https://images.unsplash.com/photo-1599582909646-4f1b4c6b8c90" />
      </div>
    </div>
  </section>

  {/* DONATE */}
  <section id="donate" className="bg-green-900 text-white py-24 px-6 text-center">
    <h2 className="text-4xl font-bold mb-6">Support Student Athletes</h2>
    <p className="max-w-3xl mx-auto mb-8">
      Your support helps build putting greens, fund mentorship, and create scholarship opportunities for students across Louisiana.
    </p>
    <button className="bg-white text-green-900 px-8 py-4 rounded-2xl font-bold">
      Donate Now
    </button>
  </section>

  {/* CONTACT */}
  <section className="py-20 px-6 bg-gray-100 text-center">
    <h2 className="text-4xl font-bold mb-6">Contact</h2>
    <p>Jay Cole — Founder</p>
    <p>info@wonputtfoundation.org</p>
    <p>Louisiana, USA</p>
  </section>

</div>

); }
