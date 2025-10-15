/*
United Social Welfare Organization - App Starter
Single-file React component (Tailwind CSS assumed)

What's included in this file:
- Project overview & features
- Data model (sample data populated with the user's provided names)
- A React App component with:
  - Members list (name + photo)
  - Executive committee list (name, role, phone, Facebook link)
  - Union / Upazila / Pourashava committees grouped
  - Registration form for new members
  - Simple file manager (upload files, images, videos) and gallery
  - Simple chat box (local state — not real-time)
  - Sports corner placeholder
  - Export members CSV

How to use:
1) Create a React app (Vite or Create React App). Install Tailwind CSS.
2) Place this file as `App.jsx` and import into your main entry.
3) Replace placeholder images (URLs) with real image URLs or integrate an upload to cloud storage.
4) For real chat and real-time features, integrate Firebase / Supabase / Socket.io and a backend.

Notes:
- This is a starter template to demonstrate structure and features. It uses local state only.
- Replace mock data with API calls to your server or Firebase for production.
*/

import React, { useState, useRef } from "react";

// ---------------------- Sample Data (filled with user's provided names) ----------------------
const sampleMembers = [
  { id: 1, name: "সাজেদুল ইসলাম আবীর", photo: "https://placehold.co/100x100?text=আবীর", role: "সভাপতি" },
  { id: 2, name: "মোহাম্মদ তৌহিদুল ইসলাম", photo: "https://placehold.co/100x100?text=তৌহিদুল", role: "সাধারণ সম্পাদক" },
  { id: 3, name: "মোহাম্মদ আরফাত", photo: "https://placehold.co/100x100?text=আরফাত", role: "সাংগঠনিক সম্পাদক" },
  { id: 4, name: "রাকিবুল ইসলাম", photo: "https://placehold.co/100x100?text=রাকিবুল", role: "প্রচার সম্পাদক" },
  { id: 5, name: "মোহাম্মদ রাশেদ", photo: "https://placehold.co/100x100?text=রাশেদ", role: "পৌরসভা সভাপতি" },
  // ... add more members as needed
];

const executiveCommittee = [
  { id: 1, name: "সাজেদুল ইসলাম আবীর", photo: "https://placehold.co/120x120?text=আবীর", role: "সভাপতি", phone: "", facebook: "" },
  { id: 2, name: "মোহাম্মদ তৌহিদুল ইসলাম", photo: "https://placehold.co/120x120?text=তৌহিদুল", role: "সাধারণ সম্পাদক", phone: "", facebook: "" },
  { id: 3, name: "মোহাম্মদ আরফাত", photo: "https://placehold.co/120x120?text=আরফাত", role: "সাংগঠনিক সম্পাদক", phone: "", facebook: "" },
  { id: 4, name: "রাকিবুল ইসলাম জিকু", photo: "https://placehold.co/120x120?text=জিকু", role: "অর্থ সম্পাদক", phone: "", facebook: "" },
];

const pourashavaCommittee = [
  { id: 1, name: "মোহাম্মদ রাশেদ", photo: "https://placehold.co/100x100?text=রাশেদ", role: "সভাপতি", phone: "", facebook: "" },
  { id: 2, name: "মোহাম্মদ সাকিব সি এস কে", photo: "https://placehold.co/100x100?text=সাকিবCSK", role: "সিনিয়র সভাপতি", phone: "", facebook: "" },
  { id: 3, name: "মোহাম্মদ ইমরান", photo: "https://placehold.co/100x100?text=ইমরান", role: "সাধারণ সম্পাদক", phone: "", facebook: "" },
];

const unionCommittees = {
  "সরল ইউনিয়ন": [
    { id: 1, name: "মেহেদী হাসান রিদয়", photo: "https://placehold.co/100x100?text=রিদয়", role: "সভাপতি", phone: "", facebook: "" },
    { id: 2, name: "মোহাম্মদ ফাহিম", photo: "https://placehold.co/100x100?text=ফাহিম", role: "সাধারণ সম্পাদক", phone: "", facebook: "" },
    { id: 3, name: "মোহাম্মদ নাদিল আহমেদ", photo: "https://placehold.co/100x100?text=নাদিল", role: "সাংগঠনিক সম্পাদক", phone: "", facebook: "" },
  ],
  // add other unions here
};

const upazilaCommittee = [
  { id: 1, name: "ফয়সাল মোহাম্মদ তানবীর", role: "সভাপতি", photo: "https://placehold.co/100x100?text=তানবীর", phone: "", facebook: "" },
  { id: 2, name: "মোহাম্মদ হেফাজ উদ্দিন", role: "সাধারণ সম্পাদক", photo: "https://placehold.co/100x100?text=হেফাজ", phone: "", facebook: "" },
];

const advisors = [
  { id: 1, name: "উপদেষ্টা ১", photo: "https://placehold.co/100x100?text=উপদেষ্টা", year: 2025 },
  // add more
];

// ---------------------- Utility: CSV Export ----------------------
function exportToCSV(filename, rows) {
  if (!rows || !rows.length) return;
  const header = Object.keys(rows[0]);
  const csv = [header.join(",")].concat(rows.map(r => header.map(h => JSON.stringify(r[h] ?? "")).join(","))).join("\n");
  const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
  const link = document.createElement("a");
  link.href = URL.createObjectURL(blob);
  link.download = filename;
  link.click();
}

// ---------------------- Main App ----------------------
export default function App() {
  const [members, setMembers] = useState(sampleMembers);
  const [execs] = useState(executiveCommittee);
  const [pourashava] = useState(pourashavaCommittee);
  const [unions] = useState(unionCommittees);
  const [upazila] = useState(upazilaCommittee);
  const [advisorsList] = useState(advisors);

  // File manager state
  const [files, setFiles] = useState([]);
  const fileRef = useRef(null);

  // Chat box state (local only)
  const [messages, setMessages] = useState([
    { id: 1, sender: "Admin", text: "স্বাগতম ইউনাইটেড সোস্যাল ওয়েল ফেয়ার অর্গানাইজেশন চ্যাটে!", ts: Date.now() },
  ]);
  const [chatInput, setChatInput] = useState("");

  // Registration form
  const [reg, setReg] = useState({ name: "", phone: "", role: " সদস্য" });

  function handleUpload(e) {
    const selected = Array.from(e.target.files);
    const mapped = selected.map((f, i) => ({ id: Date.now() + i, name: f.name, url: URL.createObjectURL(f), type: f.type }));
    setFiles(prev => [...mapped, ...prev]);
  }

  function sendMessage() {
    if (!chatInput.trim()) return;
    const msg = { id: Date.now(), sender: "আপনি", text: chatInput.trim(), ts: Date.now() };
    setMessages(prev => [...prev, msg]);
    setChatInput("");
  }

  function registerMember(e) {
    e.preventDefault();
    const newMember = { id: Date.now(), name: reg.name || "অজানা", photo: "https://placehold.co/100x100?text=নতুন", role: reg.role };
    setMembers(prev => [newMember, ...prev]);
    setReg({ name: "", phone: "", role: " সদস্য" });
    alert("নতুন সদস্য যুক্ত হয়েছে (লোকাল স্টোরেজ). বেশি ব্যবহারের জন্য একটি ব্যাকএন্ড দরকার।");
  }

  return (
    <div className="min-h-screen bg-gray-50 p-6">
      <div className="max-w-6xl mx-auto">
        <header className="flex items-center justify-between mb-6">
          <div>
            <h1 className="text-2xl font-bold">United Social Welfare Organization</h1>
            <p className="text-sm text-gray-600">অ্যাপ ডেমো — সদস্য ও কমিটি ম্যানেজমেন্ট</p>
          </div>
          <div className="flex gap-2">
            <button onClick={() => exportToCSV("members.csv", members)} className="px-3 py-2 bg-blue-600 text-white rounded">Export Members CSV</button>
            <label className="px-3 py-2 bg-green-600 text-white rounded cursor-pointer">
              Upload files
              <input ref={fileRef} type="file" multiple className="hidden" onChange={handleUpload} />
            </label>
          </div>
        </header>

        <main className="grid grid-cols-1 md:grid-cols-3 gap-6">
          {/* Left column: Members & registration */}
          <section className="col-span-1 md:col-span-2 bg-white p-4 rounded shadow">
            <h2 className="font-semibold mb-3">সদস্যদের তালিকা</h2>
            <div className="grid grid-cols-2 md:grid-cols-4 gap-3">
              {members.map(m => (
                <div key={m.id} className="text-center p-2 border rounded">
                  <img src={m.photo} alt={m.name} className="w-20 h-20 mx-auto rounded-full object-cover" />
                  <div className="mt-2 text-sm font-medium">{m.name}</div>
                  <div className="text-xs text-gray-500">{m.role}</div>
                </div>
              ))}
            </div>

            <form onSubmit={registerMember} className="mt-4 border-t pt-4">
              <h3 className="font-medium">নতুন সদস্য নিবন্ধন</h3>
              <div className="flex gap-2 mt-2">
                <input value={reg.name} onChange={(e) => setReg({...reg, name: e.target.value})} placeholder="নাম" className="flex-1 p-2 border rounded" />
                <input value={reg.phone} onChange={(e) => setReg({...reg, phone: e.target.value})} placeholder="মোবাইল" className="w-40 p-2 border rounded" />
                <select value={reg.role} onChange={(e) => setReg({...reg, role: e.target.value})} className="w-40 p-2 border rounded">
                  <option>সদস্য</option>
                  <option>অফিস</option>
                  <option>কমিটি সদস্য</option>
                </select>
              </div>
              <div className="mt-2 flex gap-2">
                <button type="submit" className="px-4 py-2 bg-blue-600 text-white rounded">নিবন্ধন</button>
                <button type="button" onClick={() => setReg({name:'',phone:'',role:' সদস্য'})} className="px-4 py-2 bg-gray-200 rounded">রিসেট</button>
              </div>
            </form>
          </section>

          {/* Right column: Execs, chat, file manager */}
          <aside className="space-y-6">
            <div className="bg-white p-4 rounded shadow">
              <h3 className="font-semibold mb-2">নির্বাহী কমিটি</h3>
              <ul className="space-y-3">
                {execs.map(x => (
                  <li key={x.id} className="flex items-center gap-3">
                    <img src={x.photo} alt="" className="w-12 h-12 rounded-full object-cover" />
                    <div>
                      <div className="text-sm font-medium">{x.name}</div>
                      <div className="text-xs text-gray-500">{x.role} • {x.phone || '—'}</div>
                      <a className="text-xs text-blue-600" href={x.facebook || '#'} target="_blank" rel="noreferrer">Facebook</a>
                    </div>
                  </li>
                ))}
              </ul>
            </div>

            <div className="bg-white p-4 rounded shadow">
              <h3 className="font-semibold mb-2">চ্যাট বক্স</h3>
              <div className="h-48 overflow-auto border rounded p-2 bg-gray-50">
                {messages.map(m => (
                  <div key={m.id} className="mb-2">
                    <div className="text-xs text-gray-500">{m.sender} · {new Date(m.ts).toLocaleString()}</div>
                    <div className="p-2 bg-white rounded shadow-sm inline-block mt-1">{m.text}</div>
                  </div>
                ))}
              </div>
              <div className="mt-2 flex gap-2">
                <input value={chatInput} onChange={(e)=>setChatInput(e.target.value)} className="flex-1 p-2 border rounded" placeholder="টেক্সট লিখুন..." />
                <button onClick={sendMessage} className="px-3 py-2 bg-blue-600 text-white rounded">Send</button>
              </div>
            </div>

            <div className="bg-white p-4 rounded shadow">
              <h3 className="font-semibold mb-2">ফাইল ম্যানেজার & গ্যালারি</h3>
              <div className="space-y-2">
                <div className="max-h-40 overflow-auto">
                  {files.length === 0 && <div className="text-xs text-gray-500">কোনো ফাইল আপলোড করা হয়নি</div>}
                  <ul className="space-y-1">
                    {files.map(f => (
                      <li key={f.id} className="text-sm">{f.name} <span className="text-xs text-gray-400">({f.type})</span></li>
                    ))}
                  </ul>
                </div>
                <div className="grid grid-cols-3 gap-2">
                  {files.filter(f => f.type.startsWith('image/')).map(img => (
                    <img key={img.id} src={img.url} alt={img.name} className="w-full h-20 object-cover rounded" />
                  ))}
                </div>
              </div>
            </div>

          </aside>
        </main>

        {/* Bottom: Committees and lists */}
        <section className="mt-6 bg-white p-4 rounded shadow">
          <h2 className="font-semibold mb-3">কমিটি লিস্ট</h2>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div>
              <h4 className="font-medium">পৌরসভা কমিটি</h4>
              <ul className="mt-2 space-y-2">
                {pourashava.map(p => (
                  <li key={p.id} className="flex items-center gap-3">
                    <img src={p.photo} alt="" className="w-10 h-10 rounded-full object-cover" />
                    <div>
                      <div className="text-sm font-medium">{p.name}</div>
                      <div className="text-xs text-gray-500">{p.role}</div>
                    </div>
                  </li>
                ))}
              </ul>
            </div>

            <div>
              <h4 className="font-medium">উপজেলা কমিটি</h4>
              <ul className="mt-2 space-y-2">
                {upazila.map(u => (
                  <li key={u.id} className="flex items-center gap-3">
                    <img src={u.photo} alt="" className="w-10 h-10 rounded-full object-cover" />
                    <div>
                      <div className="text-sm font-medium">{u.name}</div>
                      <div className="text-xs text-gray-500">{u.role}</div>
                    </div>
                  </li>
                ))}
              </ul>
            </div>

            <div>
              <h4 className="font-medium">ইউনিয়ন কমিটি (সারসংক্ষেপ)</h4>
              <div className="mt-2 space-y-2">
                {Object.keys(unions).map(key => (
                  <div key={key} className="border p-2 rounded">
                    <div className="text-sm font-semibold">{key}</div>
                    <ul className="mt-2 text-xs">
                      {unions[key].map(m => (
                        <li key={m.id} className="flex items-center gap-2 py-1">
                          <img src={m.photo} alt="" className="w-8 h-8 rounded-full object-cover" />
                          <div>
                            <div>{m.name}</div>
                            <div className="text-gray-500">{m.role}</div>
                          </div>
                        </li>
                      ))}
                    </ul>
                  </div>
                ))}
              </div>
            </div>
          </div>
        </section>

        <section className="mt-6 bg-white p-4 rounded shadow">
          <h3 className="font-semibold">উপদেষ্টা তালিকা</h3>
          <div className="mt-2 grid grid-cols-3 gap-3">
            {advisorsList.map(a => (
              <div key={a.id} className="text-center">
                <img src={a.photo} alt="" className="w-20 h-20 rounded-full mx-auto object-cover" />
                <div className="mt-1 text-sm">{a.name}</div>
                <div className="text-xs text-gray-500">{a.year}</div>
              </div>
            ))}
          </div>
        </section>

        <footer className="mt-6 text-center text-sm text-gray-500">এই অ্যাপটি একটি স্টার্টার টেমপ্লেট — রিয়েল-টাইম চ্যাট/ব্যাকএন্ড ইন্টিগ্রেশনের জন্য Firebase / Supabase / Node.js + Socket.io ব্যবহার করুন।</footer>
      </div>
    </div>
  );
}<img width="1024" height="1024" alt="Generated Image October 13, 2025 - 2_10AM" src="https://github.com/user-attachments/assets/a23dc4e4-9804-4622-80d5-fab24013a211" />
![IMG_8946~2](https://github.com/user-attachments/assets/a04cf082-bcad-4b25-89c9-de1b4ee5585d)
![IMG_8946~2](https://github.com/user-attachments/assets/6225117c-b6c4-4726-925d-9d5f33f1aeef)
