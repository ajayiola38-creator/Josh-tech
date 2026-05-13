# Josh-tech
export default function JoshTechWebsite() { return ( <div className="min-h-screen bg-white text-slate-800 font-sans"> {/* Header */} <header className="bg-slate-900 text-white shadow-lg sticky top-0 z-50"> <div className="max-w-7xl mx-auto flex items-center justify-between px-6 py-4"> <div className="flex items-center gap-3"> <div className="w-12 h-12 rounded-full bg-green-600 flex items-center justify-center text-2xl font-bold"> JT </div> <div> <h1 className="text-2xl font-bold text-green-400">Josh Tech</h1> <p className="text-sm text-slate-300">Serving You Better</p> </div> </div>

<nav className="hidden md:flex gap-8 text-lg">
        <a href="#home" className="hover:text-green-400 transition">Home</a>
        <a href="#about" className="hover:text-green-400 transition">About</a>
        <a href="#services" className="hover:text-green-400 transition">Services</a>
        <a href="#contact" className="hover:text-green-400 transition">Contact</a>
      </nav>
    </div>
  </header>

  {/* Hero Section */}
  <section
    id="home"
    className="relative bg-gradient-to-r from-slate-950 to-slate-800 text-white overflow-hidden"
  >
    <div className="max-w-7xl mx-auto grid md:grid-cols-2 gap-10 items-center px-6 py-20">
      <div>
        <span className="bg-green-600 text-white px-4 py-2 rounded-full text-sm">
          CAC Registration Experts
        </span>

        <h2 className="text-5xl md:text-6xl font-extrabold leading-tight mt-6">
          CAC Registration & Post Incorporation Services
        </h2>

        <p className="mt-6 text-lg text-slate-300 leading-relaxed">
          We make business registration simple, fast and stress-free so you can focus on growing your business.
        </p>

        <div className="flex gap-4 mt-8 flex-wrap">
          <a
            href="#registration"
            className="bg-green-600 hover:bg-green-700 transition px-6 py-3 rounded-xl text-lg font-semibold"
          >
            Register Now
          </a>

          <a
            href="#contact"
            className="border border-white hover:bg-white hover:text-slate-900 transition px-6 py-3 rounded-xl text-lg font-semibold"
          >
            Contact Us
          </a>
        </div>
      </div>

      <div className="relative">
        <img
          src="/mnt/data/file_00000000ae0871f88b35d07f1bb25cc8"
          alt="Josh Tech CAC"
          className="rounded-3xl shadow-2xl border-4 border-green-500"
        />
      </div>
    </div>
  </section>

  {/* About Section */}
  <section id="about" className="py-20 bg-slate-50">
    <div className="max-w-6xl mx-auto px-6 text-center">
      <h2 className="text-4xl font-bold text-slate-900">About Josh Tech</h2>
      <div className="w-24 h-1 bg-green-600 mx-auto mt-4 rounded-full"></div>

      <p className="mt-8 text-lg text-slate-600 leading-relaxed max-w-4xl mx-auto">
        Josh Tech is a trusted CAC registration and business support brand dedicated to helping entrepreneurs and businesses register legally and operate successfully in Nigeria. We provide fast, reliable and affordable CAC registration services, post incorporation services and expert support.
      </p>

      <div className="grid md:grid-cols-4 gap-6 mt-14">
        {[
          '100% Compliant',
          'Fast & Reliable',
          'Expert Support',
          'Affordable Pricing',
        ].map((item, index) => (
          <div
            key={index}
            className="bg-white rounded-2xl shadow-lg p-6 hover:-translate-y-2 transition"
          >
            <div className="text-4xl mb-4">✔️</div>
            <h3 className="font-semibold text-lg">{item}</h3>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* Services */}
  <section id="services" className="py-20 bg-white">
    <div className="max-w-7xl mx-auto px-6">
      <div className="text-center mb-16">
        <h2 className="text-4xl font-bold text-slate-900">Our Services</h2>
        <div className="w-24 h-1 bg-green-600 mx-auto mt-4 rounded-full"></div>
      </div>

      <div className="grid md:grid-cols-2 gap-10">
        <div className="bg-slate-900 text-white rounded-3xl p-10 shadow-2xl">
          <h3 className="text-3xl font-bold text-green-400 mb-6">
            CAC Registration
          </h3>

          <ul className="space-y-4 text-lg">
            <li>✔ Business Name Registration</li>
            <li>✔ Company Incorporation</li>
            <li>✔ NGO Registration</li>
            <li>✔ Trustees Registration</li>
            <li>✔ Limited Partnership Registration</li>
          </ul>
        </div>

        <div className="bg-green-600 text-white rounded-3xl p-10 shadow-2xl">
          <h3 className="text-3xl font-bold mb-6">
            Post Incorporation Services
          </h3>

          <ul className="space-y-4 text-lg">
            <li>✔ Business Name Renewal</li>
            <li>✔ Annual Returns Filing</li>
            <li>✔ Change of Directors/Secretaries</li>
            <li>✔ Change of Name</li>
            <li>✔ Company Profile Update</li>
            <li>✔ Other CAC Compliance Services</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  {/* Registration Form */}
  <section id="registration" className="py-20 bg-slate-100">
    <div className="max-w-4xl mx-auto px-6">
      <div className="bg-white rounded-3xl shadow-2xl p-10">
        <div className="text-center mb-10">
          <h2 className="text-4xl font-bold text-slate-900">
            CAC Registration Form
          </h2>
          <p className="mt-4 text-slate-600 text-lg">
            Kindly fill the form below for your CAC registration.
          </p>
        </div>

        <form className="grid md:grid-cols-2 gap-6">
          <input
            type="text"
            placeholder="Full Name"
            className="border border-slate-300 rounded-xl px-5 py-4 outline-none focus:ring-2 focus:ring-green-500"
          />

          <input
            type="tel"
            placeholder="Phone Number"
            className="border border-slate-300 rounded-xl px-5 py-4 outline-none focus:ring-2 focus:ring-green-500"
          />

          <input
            type="email"
            placeholder="Email Address"
            className="border border-slate-300 rounded-xl px-5 py-4 outline-none focus:ring-2 focus:ring-green-500"
          />

          <select className="border border-slate-300 rounded-xl px-5 py-4 outline-none focus:ring-2 focus:ring-green-500">
            <option>Select Registration Type</option>
            <option>Business Name Registration</option>
            <option>Company Incorporation</option>
            <option>NGO Registration</option>
            <option>Trustees Registration</option>
            <option>Limited Partnership Registration</option>
          </select>

          <input
            type="text"
            placeholder="Preferred Business Name"
            className="md:col-span-2 border border-slate-300 rounded-xl px-5 py-4 outline-none focus:ring-2 focus:ring-green-500"
          />

          <textarea
            rows="5"
            placeholder="Additional Information"
            className="md:col-span-2 border border-slate-300 rounded-xl px-5 py-4 outline-none focus:ring-2 focus:ring-green-500"
          ></textarea>

          <button
            type="submit"
            className="md:col-span-2 bg-slate-900 hover:bg-slate-800 text-white text-lg font-semibold py-4 rounded-xl transition"
          >
            Submit Registration
          </button>
        </form>
      </div>
    </div>
  </section>

  {/* Contact */}
  <section id="contact" className="py-20 bg-slate-900 text-white">
    <div className="max-w-6xl mx-auto px-6 grid md:grid-cols-2 gap-10 items-center">
      <div>
        <h2 className="text-4xl font-bold text-green-400">Contact Us</h2>
        <p className="mt-6 text-lg text-slate-300 leading-relaxed">
          Ready to register your business? Reach out to Josh Tech today and enjoy seamless CAC registration services.
        </p>

        <div className="mt-8 space-y-4 text-lg">
          <p>📞 09025872507</p>
          <p>📧 joshtech@gmail.com</p>
          <p>📍 Ibadan, Nigeria</p>
        </div>
      </div>

      <div className="bg-white text-slate-900 rounded-3xl p-10 shadow-2xl">
        <h3 className="text-2xl font-bold mb-6">Quick Message</h3>

        <form className="space-y-5">
          <input
            type="text"
            placeholder="Your Name"
            className="w-full border border-slate-300 rounded-xl px-5 py-4 outline-none focus:ring-2 focus:ring-green-500"
          />

          <input
            type="email"
            placeholder="Your Email"
            className="w-full border border-slate-300 rounded-xl px-5 py-4 outline-none focus:ring-2 focus:ring-green-500"
          />

          <textarea
            rows="5"
            placeholder="Your Message"
            className="w-full border border-slate-300 rounded-xl px-5 py-4 outline-none focus:ring-2 focus:ring-green-500"
          ></textarea>

          <button
            type="submit"
            className="w-full bg-green-600 hover:bg-green-700 text-white py-4 rounded-xl text-lg font-semibold transition"
          >
            Send Message
          </button>
        </form>
      </div>
    </div>
  </section>

  {/* Footer */}
        {/* WhatsApp Floating Button */}
  <a
    href="https://wa.me/2349025872507"
    target="_blank"
    rel="noopener noreferrer"
    className="fixed bottom-6 right-6 bg-green-500 hover:bg-green-600 text-white p-4 rounded-full shadow-2xl z-50 transition"
  >
    💬
  </a>

  {/* FAQ Section */}
  <section className="py-20 bg-white">
    <div className="max-w-5xl mx-auto px-6">
      <div className="text-center mb-14">
        <h2 className="text-4xl font-bold text-slate-900">Frequently Asked Questions</h2>
        <div className="w-24 h-1 bg-green-600 mx-auto mt-4 rounded-full"></div>
      </div>

      <div className="space-y-6">
        {[
          {
            q: 'How long does CAC registration take?',
            a: 'Business registration can take between 2-7 working days depending on approval.',
          },
          {
            q: 'Can I register an NGO?',
            a: 'Yes, Josh Tech handles NGO and trustee registrations professionally.',
          },
          {
            q: 'Do you offer post incorporation services?',
            a: 'Yes, including annual returns filing, business name renewal and company updates.',
          },
        ].map((faq, index) => (
          <div
            key={index}
            className="bg-slate-100 rounded-2xl p-6 shadow-md"
          >
            <h3 className="text-xl font-bold text-slate-900">{faq.q}</h3>
            <p className="mt-3 text-slate-600 text-lg">{faq.a}</p>
          </div>
        ))}
      </div>
    </div>
  </section>

  {/* CTA Banner */}
  <section className="bg-green-600 text-white py-16">
    <div className="max-w-6xl mx-auto px-6 flex flex-col md:flex-row items-center justify-between gap-8">
      <div>
        <h2 className="text-4xl font-bold">Ready To Register Your Business?</h2>
        <p className="mt-4 text-lg text-green-100">
          Let Josh Tech help you process your CAC registration quickly and stress-free.
        </p>
      </div>

      <a
        href="#registration"
        className="bg-white text-green-700 px-8 py-4 rounded-2xl text-lg font-bold hover:scale-105 transition"
      >
        Start Registration
      </a>
    </div>
  </section>

  {/* Footer */}
  <footer className="bg-black text-slate-400 text-center py-6">
    <p>
      © 2026 Josh Tech. All Rights Reserved.
    </p>
  </footer>
</div>

); }