# Whale.Com
A starting business aimed at helping you save as much figures as possible with our affordable service
/*
ReachMore - Single-file React landing page (Tailwind + Framer Motion)
Usage:
1. Create a React app (Vite or Create React App).
2. Install dependencies: `npm install framer-motion`
3. Ensure TailwindCSS is configured in your project.
4. Drop this file into `src/components/ReachMoreLanding.jsx` and import it from App.jsx.
5. Deploy to Vercel/Netlify for instant hosting.

Notes:
- Contact form uses `mailto:` fallback for direct emailing. Integrate Formspree, Netlify Forms, or your backend for production.
- Replace `you@company.com` with your email in the CONTACT_FORM_EMAIL constant.
- All visuals are made with SVG and Tailwind; replace logos and images as desired.
*/

import React from 'react'
import { motion } from 'framer-motion'

const CONTACT_FORM_EMAIL = 'you@company.com' // <-- replace with your email

export default function ReachMoreLanding() {
  return (
    <div className="min-h-screen bg-gradient-to-b from-black via-gray-900 to-white text-white antialiased">
      <main className="max-w-6xl mx-auto px-6 lg:px-8 py-12">
        {/* NAV */}
        <nav className="flex items-center justify-between py-4">
          <div className="flex items-center gap-3">
            <div className="w-10 h-10 rounded-full bg-white/10 flex items-center justify-center text-lg font-bold">RM</div>
            <div className="leading-tight">
              <div className="font-semibold text-sm tracking-wide">ReachMore</div>
              <div className="text-xs text-white/60">Growth · Efficiency · Scale</div>
            </div>
          </div>
          <div className="flex items-center gap-4">
            <a href="#features" className="text-sm hover:underline text-white/80">Features</a>
            <a href="#pricing" className="text-sm hover:underline text-white/80">Pricing</a>
            <a href="#contact" className="bg-white/6 px-4 py-2 rounded-full text-sm hover:bg-white/10">Contact</a>
          </div>
        </nav>

        {/* HERO */}
        <header className="grid grid-cols-1 lg:grid-cols-2 gap-8 items-center py-16">
          <motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.8 }}>
            <h1 className="text-4xl sm:text-5xl lg:text-6xl font-extrabold leading-tight">
              We help businesses <span className="bg-clip-text text-transparent bg-gradient-to-r from-white to-gray-300">reach more people</span>, save multiple figures, and solve the
              problems that stop growth.
            </h1>

            <p className="mt-6 text-lg text-white/80 max-w-xl">A full-stack growth engine — strategy, funnel optimization, automated outreach, and productized solutions designed for measurable ROI.</p>

            <div className="mt-8 flex gap-4 flex-wrap">
              <a href={`mailto:${CONTACT_FORM_EMAIL}?subject=Interested%20in%20ReachMore`} className="inline-flex items-center gap-3 rounded-full px-6 py-3 bg-white text-black font-semibold shadow-lg hover:scale-[1.02] transition-transform">
                Talk to the Founder
              </a>
              <a href="#features" className="inline-flex items-center gap-2 rounded-full px-5 py-3 border border-white/10 text-white/90 hover:bg-white/5 transition">See How It Works</a>
            </div>

            <div className="mt-8 grid grid-cols-2 sm:grid-cols-4 gap-3 text-xs text-white/60">
              <div className="space-y-1">
                <div className="text-sm font-bold">$2.7M</div>
                <div>Client revenue generated</div>
              </div>
              <div className="space-y-1">
                <div className="text-sm font-bold">120+</div>
                <div>Campaigns executed</div>
              </div>
              <div className="space-y-1">
                <div className="text-sm font-bold">85%</div>
                <div>Average conversion lift</div>
              </div>
              <div className="space-y-1">
                <div className="text-sm font-bold">1.4x</div>
                <div>Average ROI (first 90 days)</div>
              </div>
            </div>
          </motion.div>

          {/* Animated product/service mock */}
          <motion.div className="relative" initial={{ opacity: 0, scale: 0.98 }} animate={{ opacity: 1, scale: 1 }} transition={{ duration: 0.9 }}>
            <div className="rounded-2xl p-6 bg-gradient-to-br from-white/6 to-white/3 backdrop-blur-sm border border-white/6">
              <div className="flex items-center justify-between">
                <div>
                  <div className="text-xs text-white/60">DASHBOARD PREVIEW</div>
                  <div className="text-2xl font-semibold mt-2">Campaign Pulse</div>
                </div>
                <div className="text-right text-sm text-white/50">Realtime • Insights</div>
              </div>

              <div className="mt-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div className="space-y-3">
                  <div className="h-28 rounded-lg bg-gradient-to-r from-white/8 to-white/3 p-4 flex flex-col justify-between">
                    <div className="text-xs text-white/70">Leads Generated</div>
                    <div className="font-bold text-3xl">1,254</div>
                  </div>
                  <div className="h-20 rounded-lg bg-white/6 p-3 flex items-center justify-between">
                    <div>
                      <div className="text-xs text-white/70">Avg. CPA</div>
                      <div className="font-semibold">$12.40</div>
                    </div>
                    <div className="text-sm text-white/60">↓ 18% vs last</div>
                  </div>
                </div>

                <div className="space-y-3">
                  <div className="h-40 rounded-lg bg-white/6 p-4"> 
                    {/* placeholder chart */}
                    <svg viewBox="0 0 100 40" className="w-full h-full" preserveAspectRatio="none">
                      <polyline fill="none" stroke="#fff" strokeWidth="1.5" points="0,30 10,20 20,18 30,15 40,10 50,12 60,6 70,8 80,4 90,2 100,0" strokeOpacity="0.85" />
                    </svg>
                  </div>
                  <div className="h-12 rounded-lg bg-white/4 p-3 flex items-center justify-between">
                    <div className="text-xs">Engagement</div>
                    <div className="font-semibold">+42%</div>
                  </div>
                </div>
              </div>

            </div>

            {/* subtle floating cards */}
            <motion.div initial={{ x: 20, y: -10, opacity: 0 }} animate={{ x: 0, y: 0, opacity: 1 }} transition={{ delay: 0.6 }} className="absolute -bottom-6 left-6 w-44 p-3 rounded-xl bg-white/5 border border-white/6">
              <div className="text-xs text-white/70">Automations</div>
              <div className="font-bold">Email + SMS Funnels</div>
            </motion.div>

            <motion.div initial={{ x: -20, y: 10, opacity: 0 }} animate={{ x: 0, y: 0, opacity: 1 }} transition={{ delay: 0.8 }} className="absolute -top-6 right-6 w-48 p-3 rounded-xl bg-white/5 border border-white/6">
              <div className="text-xs text-white/70">AI Optimizer</div>
              <div className="font-bold">Bid & Creative Tuning</div>
            </motion.div>

          </motion.div>
        </header>

        {/* FEATURES */}
        <section id="features" className="mt-16 py-12">
          <h3 className="text-2xl font-bold">What we do — productized services that compound</h3>
          <p className="mt-3 text-white/70 max-w-2xl">We are the outsourced growth engine for companies that want predictable customer acquisition and sustainable margins. Pick one or stack services.</p>

          <div className="mt-8 grid grid-cols-1 md:grid-cols-3 gap-6">
            {FEATURE_CARDS.map((c, i) => (
              <motion.div key={i} whileHover={{ y: -6 }} className="p-6 rounded-2xl bg-white/4 border border-white/6"> 
                <div className="flex items-start gap-4">
                  <div className="w-12 h-12 rounded-lg flex items-center justify-center bg-white/8">{c.icon}</div>
                  <div>
                    <div className="font-semibold">{c.title}</div>
                    <div className="text-sm text-white/70 mt-2">{c.desc}</div>
                  </div>
                </div>
              </motion.div>
            ))}
          </div>
        </section>

        {/* CASE STUDIES */}
        <section className="mt-16 py-12">
          <div className="flex items-center justify-between">
            <h3 className="text-2xl font-bold">Case studies — real, measurable wins</h3>
            <a href="#pricing" className="text-sm text-white/70 hover:underline">See pricing & plans</a>
          </div>

          <div className="mt-6 grid grid-cols-1 md:grid-cols-3 gap-6">
            {CASE_STUDIES.map((s, i) => (
              <motion.div key={i} whileHover={{ scale: 1.02 }} className="p-6 rounded-2xl bg-gradient-to-br from-white/3 to-white/6 border border-white/6">
                <div className="text-xs text-white/60">{s.industry}</div>
                <div className="font-bold text-lg mt-2">{s.headline}</div>
                <div className="text-sm text-white/70 mt-3">{s.summary}</div>
                <div className="mt-4 text-sm font-semibold">Result: <span className="text-white/90">{s.result}</span></div>
              </motion.div>
            ))}
          </div>
        </section>

        {/* PRICING */}
        <section id="pricing" className="mt-16 py-12">
          <h3 className="text-2xl font-bold">Pricing — simple, outcome-focused</h3>
          <p className="mt-3 text-white/70 max-w-2xl">We bill for results and retainers. Choose a launch package, growth retainer or enterprise plan.</p>

          <div className="mt-8 grid grid-cols-1 md:grid-cols-3 gap-6">
            {PRICING_PLANS.map((p, i) => (
              <motion.div key={i} whileHover={{ y: -6 }} className={`p-6 rounded-2xl border ${p.featured ? 'bg-white/6 border-white/8' : 'bg-white/4 border-white/6'}`}>
                <div className="text-xs text-white/70">{p.type}</div>
                <div className="font-bold text-2xl mt-2">{p.price}</div>
                <div className="text-sm text-white/70 mt-3">{p.desc}</div>
                <ul className="mt-4 text-sm space-y-2">
                  {p.items.map((it, idx) => <li key={idx}>• {it}</li>)}
                </ul>
                <a href={`mailto:${CONTACT_FORM_EMAIL}?subject=Inquiry%20about%20${encodeURIComponent(p.type)}`} className="inline-block mt-6 rounded-full px-5 py-3 bg-white text-black font-semibold">Get Started</a>
              </motion.div>
            ))}
          </div>
        </section>

        {/* FAQ */}
        <section className="mt-16 py-12">
          <h3 className="text-2xl font-bold">FAQ</h3>
          <div className="mt-6 grid grid-cols-1 md:grid-cols-2 gap-6">
            {FAQS.map((f,i)=> (
              <details key={i} className="p-4 rounded-xl bg-white/4 border border-white/6">
                <summary className="font-semibold cursor-pointer">{f.q}</summary>
                <div className="mt-2 text-sm text-white/70">{f.a}</div>
              </details>
            ))}
          </div>
        </section>

        {/* CONTACT */}
        <section id="contact" className="mt-16 py-12">
          <div className="grid grid-cols-1 lg:grid-cols-2 gap-8">
            <div>
              <h3 className="text-2xl font-bold">Work with us</h3>
              <p className="mt-3 text-white/70">Ready to scale? Schedule a direct conversation with the founder (that's you). We prioritise clients who want measurable outcomes.</p>

              <div className="mt-6 space-y-3">
                <div className="text-sm">Email</div>
                <a href={`mailto:${CONTACT_FORM_EMAIL}`} className="block font-semibold">{CONTACT_FORM_EMAIL}</a>

                <div className="text-sm mt-4">Address</div>
                <div className="text-sm text-white/70">Virtual HQ — Serving global clients</div>

                <div className="mt-6">
                  <a href={`mailto:${CONTACT_FORM_EMAIL}?subject=I%20want%20to%20scale`} className="inline-block rounded-full px-5 py-3 bg-white text-black font-semibold">Contact Founder</a>
                </div>
              </div>
            </div>

            <div>
              <form onSubmit={(e)=>{ e.preventDefault(); const name = e.target.name.value; const email = e.target.email.value; const message = e.target.message.value; const mail = `mailto:${CONTACT_FORM_EMAIL}?subject=${encodeURIComponent('Website inquiry from ' + name)}&body=${encodeURIComponent('Name: '+name+'\nEmail: '+email+'\n\n'+message)}`; window.location.href = mail; }} className="space-y-4 p-6 rounded-2xl bg-white/4 border border-white/6">
                <div>
                  <label className="text-sm block mb-1">Name</label>
                  <input name="name" required className="w-full rounded-md bg-white/6 p-3 outline-none" />
                </div>
                <div>
                  <label className="text-sm block mb-1">Email</label>
                  <input name="email" type="email" required className="w-full rounded-md bg-white/6 p-3 outline-none" />
                </div>
                <div>
                  <label className="text-sm block mb-1">Message</label>
                  <textarea name="message" rows={5} required className="w-full rounded-md bg-white/6 p-3 outline-none" />
                </div>
                <div className="flex items-center gap-3">
                  <button type="submit" className="rounded-full px-5 py-3 bg-white text-black font-semibold">Send Message</button>
                  <div className="text-sm text-white/60">Or email directly: <a href={`mailto:${CONTACT_FORM_EMAIL}`} className="underline">{CONTACT_FORM_EMAIL}</a></div>
                </div>
              </form>
            </div>
          </div>
        </section>

        {/* FOOTER */}
        <footer className="mt-16 py-8 text-white/70 border-t border-white/6">
          <div className="flex items-center justify-between">
            <div>© {new Date().getFullYear()} ReachMore. All rights reserved.</div>
            <div className="text-sm">Built for founders who want results.</div>
          </div>
        </footer>

      </main>
    </div>
  )
}

/* Content arrays */

const FEATURE_CARDS = [
  { title: 'Funnel Design & CRO', desc: 'Conversion-first funnels, landing pages and A/B testing to maximise LTV.', icon: <svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 6h18" stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/><path d="M7 12h10" stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/><path d="M10 18h4" stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/></svg> },
  { title: 'Paid Media & Creatives', desc: 'Performance creative stacks, scalable ad funnels across channels.', icon: <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><path d="M12 2v20" stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/><path d="M5 8h14" stroke="currentColor" strokeWidth="1.5" strokeLinecap="round" strokeLinejoin="round"/></svg> },
  { title: 'Automations & CRM', desc: 'Email, SMS and CRM automations that reduce churn and lift AOV.', icon: <svg width="18" height="18" viewBox="0 0 24 24" fill="none"><rect x="3" y="4" width="18" height="16" rx="2" stroke="currentColor" strokeWidth="1.5"/></svg> },
]

const CASE_STUDIES = [
  { industry: 'E-commerce', headline: 'From R60k/mo to R420k/mo in 4 months', summary: 'Launched a targeted funnel, retargeting creatives and cart recovery automations.', result: '7x revenue — profit positive in month 2' },
  { industry: 'SaaS', headline: 'Reducing CAC by 38%', summary: 'Optimised trial flows, introduced content-led onboarding and paid search restructuring.', result: 'Lower churn and scalable trials' },
  { industry: 'Local services', headline: 'Doubling lead quality', summary: 'Geo-focused campaigns and reputation funnels to increase qualified enquiries.', result: '2x qualified leads in 60 days' },
]

const PRICING_PLANS = [
  { type: 'Launch', price: '$3,999', desc: '90-day growth launch. Ideal for product-market fit and immediate scale.', items: ['Funnel design','Creative production','Setup & tracking'], featured: false },
  { type: 'Growth Retainer', price: '$6,999/mo', desc: 'Ongoing optimisation, ad spend management and creative rotation.', items: ['Weekly optimisation','Manager access','Quarterly strategy'], featured: true },
  { type: 'Enterprise', price: 'Custom', desc: 'Tailored teams, white-glove integration and guaranteed KPIs.', items: ['Dedicated team','SLA & reporting','Custom tooling'], featured: false },
]

const FAQS = [
  { q: 'How quickly can we see results?', a: 'Most clients see measurable improvements within 30–90 days depending on funnel maturity and ad spend.' },
  { q: 'Do you run ads or just consult?', a: 'We run full campaigns end-to-end or plug into existing teams — whichever is faster for outcomes.' },
  { q: 'Can you integrate with our tools?', a: 'Yes — we specialise in PostHog, HubSpot, Klaviyo, Shopify, and major ad platforms.' },
]
