import { useState } from "react";

const COLORS = {
  bg: "#0A0A0F",
  surface: "#13131A",
  card: "#1C1C28",
  accent: "#FF6B35",
  gold: "#F5C842",
  green: "#2ECC8A",
  text: "#F0EDE8",
  muted: "#8A8699",
  border: "#2A2A3A",
};

const FONTS = `
  @import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@300;400;500;600&family=Playfair+Display:ital,wght@0,700;1,400&display=swap');
`;

const style = `
  ${FONTS}
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: ${COLORS.bg}; color: ${COLORS.text}; font-family: 'DM Sans', sans-serif; }
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: ${COLORS.surface}; }
  ::-webkit-scrollbar-thumb { background: ${COLORS.accent}; border-radius: 3px; }

  .platform { min-height: 100vh; background: ${COLORS.bg}; }

  /* NAV */
  .nav { position: sticky; top: 0; z-index: 100; background: rgba(10,10,15,0.9); backdrop-filter: blur(12px); border-bottom: 1px solid ${COLORS.border}; padding: 0 2rem; display: flex; align-items: center; justify-content: space-between; height: 64px; }
  .nav-logo { font-family: 'Bebas Neue', sans-serif; font-size: 1.6rem; letter-spacing: 3px; background: linear-gradient(135deg, ${COLORS.accent}, ${COLORS.gold}); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
  .nav-tabs { display: flex; gap: 0.25rem; }
  .nav-tab { background: none; border: none; color: ${COLORS.muted}; font-family: 'DM Sans', sans-serif; font-size: 0.85rem; font-weight: 500; padding: 0.5rem 1rem; border-radius: 8px; cursor: pointer; transition: all 0.2s; letter-spacing: 0.5px; }
  .nav-tab:hover { color: ${COLORS.text}; background: ${COLORS.card}; }
  .nav-tab.active { color: ${COLORS.accent}; background: rgba(255,107,53,0.12); }
  .nav-btn { background: ${COLORS.accent}; color: white; border: none; padding: 0.5rem 1.25rem; border-radius: 8px; font-family: 'DM Sans', sans-serif; font-size: 0.85rem; font-weight: 600; cursor: pointer; transition: all 0.2s; letter-spacing: 0.5px; }
  .nav-btn:hover { background: #ff8255; transform: translateY(-1px); }

  /* HERO */
  .hero { position: relative; padding: 6rem 2rem 5rem; text-align: center; overflow: hidden; }
  .hero::before { content: ''; position: absolute; inset: 0; background: radial-gradient(ellipse 80% 60% at 50% 0%, rgba(255,107,53,0.15) 0%, transparent 70%), radial-gradient(ellipse 60% 40% at 80% 80%, rgba(245,200,66,0.08) 0%, transparent 60%); pointer-events: none; }
  .hero-tag { display: inline-block; background: rgba(255,107,53,0.15); border: 1px solid rgba(255,107,53,0.3); color: ${COLORS.accent}; font-size: 0.75rem; font-weight: 600; letter-spacing: 2.5px; padding: 0.4rem 1rem; border-radius: 999px; margin-bottom: 1.5rem; text-transform: uppercase; }
  .hero h1 { font-family: 'Bebas Neue', sans-serif; font-size: clamp(3.5rem, 8vw, 6.5rem); line-height: 0.95; letter-spacing: 4px; margin-bottom: 1.25rem; }
  .hero h1 span { display: block; background: linear-gradient(135deg, ${COLORS.accent} 0%, ${COLORS.gold} 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
  .hero p { max-width: 520px; margin: 0 auto 2.5rem; color: ${COLORS.muted}; font-size: 1.05rem; line-height: 1.7; }
  .hero-actions { display: flex; gap: 1rem; justify-content: center; flex-wrap: wrap; }
  .btn-primary { background: linear-gradient(135deg, ${COLORS.accent}, #e8552a); color: white; border: none; padding: 0.85rem 2rem; border-radius: 10px; font-family: 'DM Sans', sans-serif; font-size: 0.95rem; font-weight: 600; cursor: pointer; transition: all 0.25s; }
  .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(255,107,53,0.35); }
  .btn-ghost { background: transparent; color: ${COLORS.text}; border: 1px solid ${COLORS.border}; padding: 0.85rem 2rem; border-radius: 10px; font-family: 'DM Sans', sans-serif; font-size: 0.95rem; font-weight: 500; cursor: pointer; transition: all 0.25s; }
  .btn-ghost:hover { border-color: ${COLORS.accent}; color: ${COLORS.accent}; }

  /* STATS BAR */
  .stats { display: flex; gap: 0; border-top: 1px solid ${COLORS.border}; border-bottom: 1px solid ${COLORS.border}; background: ${COLORS.surface}; }
  .stat { flex: 1; text-align: center; padding: 1.5rem 1rem; border-right: 1px solid ${COLORS.border}; }
  .stat:last-child { border-right: none; }
  .stat-num { font-family: 'Bebas Neue', sans-serif; font-size: 2rem; letter-spacing: 2px; color: ${COLORS.accent}; }
  .stat-label { font-size: 0.75rem; color: ${COLORS.muted}; letter-spacing: 1px; text-transform: uppercase; margin-top: 0.15rem; }

  /* MAIN LAYOUT */
  .main { max-width: 1100px; margin: 0 auto; padding: 3rem 2rem; }
  .section-header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 2rem; }
  .section-title { font-family: 'Bebas Neue', sans-serif; font-size: 1.8rem; letter-spacing: 3px; }
  .section-title span { color: ${COLORS.accent}; }
  .tag { display: inline-block; font-size: 0.7rem; font-weight: 600; letter-spacing: 1.5px; padding: 0.25rem 0.65rem; border-radius: 999px; text-transform: uppercase; }
  .tag-event { background: rgba(255,107,53,0.15); color: ${COLORS.accent}; }
  .tag-resource { background: rgba(46,204,138,0.15); color: ${COLORS.green}; }
  .tag-org { background: rgba(245,200,66,0.15); color: ${COLORS.gold}; }

  /* CARDS GRID */
  .grid { display: grid; gap: 1.25rem; }
  .grid-3 { grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); }
  .grid-2 { grid-template-columns: repeat(auto-fill, minmax(360px, 1fr)); }

  /* EVENT CARD */
  .card { background: ${COLORS.card}; border: 1px solid ${COLORS.border}; border-radius: 14px; padding: 1.5rem; transition: all 0.25s; cursor: pointer; position: relative; overflow: hidden; }
  .card::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 3px; background: linear-gradient(90deg, ${COLORS.accent}, ${COLORS.gold}); opacity: 0; transition: opacity 0.25s; }
  .card:hover { border-color: rgba(255,107,53,0.3); transform: translateY(-3px); box-shadow: 0 12px 32px rgba(0,0,0,0.4); }
  .card:hover::before { opacity: 1; }
  .card-meta { display: flex; align-items: center; justify-content: space-between; margin-bottom: 1rem; }
  .card h3 { font-size: 1.05rem; font-weight: 600; margin-bottom: 0.5rem; line-height: 1.4; }
  .card p { color: ${COLORS.muted}; font-size: 0.88rem; line-height: 1.6; }
  .card-footer { display: flex; align-items: center; justify-content: space-between; margin-top: 1.25rem; padding-top: 1rem; border-top: 1px solid ${COLORS.border}; }
  .card-author { display: flex; align-items: center; gap: 0.5rem; font-size: 0.82rem; color: ${COLORS.muted}; }
  .avatar { width: 26px; height: 26px; border-radius: 999px; display: flex; align-items: center; justify-content: center; font-size: 0.7rem; font-weight: 700; flex-shrink: 0; }
  .card-date { font-size: 0.78rem; color: ${COLORS.muted}; }
  .join-btn { background: rgba(255,107,53,0.12); color: ${COLORS.accent}; border: 1px solid rgba(255,107,53,0.25); padding: 0.35rem 0.85rem; border-radius: 6px; font-size: 0.78rem; font-weight: 600; cursor: pointer; transition: all 0.2s; font-family: 'DM Sans', sans-serif; }
  .join-btn:hover { background: ${COLORS.accent}; color: white; }
  .join-btn.joined { background: rgba(46,204,138,0.12); color: ${COLORS.green}; border-color: rgba(46,204,138,0.25); }
  .join-btn.joined:hover { background: ${COLORS.green}; color: white; }

  /* ORG CARD */
  .org-card { background: ${COLORS.card}; border: 1px solid ${COLORS.border}; border-radius: 14px; padding: 1.75rem; display: flex; gap: 1.25rem; align-items: flex-start; transition: all 0.25s; }
  .org-card:hover { border-color: rgba(245,200,66,0.3); transform: translateY(-2px); }
  .org-icon { width: 52px; height: 52px; border-radius: 12px; display: flex; align-items: center; justify-content: center; font-size: 1.5rem; flex-shrink: 0; }
  .org-info h3 { font-weight: 600; margin-bottom: 0.4rem; }
  .org-info p { color: ${COLORS.muted}; font-size: 0.85rem; line-height: 1.5; }
  .org-tags { display: flex; flex-wrap: wrap; gap: 0.4rem; margin-top: 0.85rem; }

  /* RESOURCE CARD */
  .res-card { background: ${COLORS.card}; border: 1px solid ${COLORS.border}; border-radius: 14px; padding: 1.5rem; display: flex; gap: 1rem; align-items: center; transition: all 0.25s; }
  .res-card:hover { border-color: rgba(46,204,138,0.3); }
  .res-icon { width: 44px; height: 44px; border-radius: 10px; background: rgba(46,204,138,0.1); display: flex; align-items: center; justify-content: center; font-size: 1.25rem; flex-shrink: 0; }
  .res-body { flex: 1; }
  .res-body h4 { font-weight: 600; font-size: 0.95rem; margin-bottom: 0.25rem; }
  .res-body p { color: ${COLORS.muted}; font-size: 0.82rem; }
  .res-dl { background: rgba(46,204,138,0.1); color: ${COLORS.green}; border: none; border-radius: 7px; padding: 0.4rem 0.85rem; font-size: 0.78rem; font-weight: 600; cursor: pointer; font-family: 'DM Sans', sans-serif; transition: all 0.2s; }
  .res-dl:hover { background: ${COLORS.green}; color: white; }

  /* MODAL */
  .overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.7); backdrop-filter: blur(4px); z-index: 200; display: flex; align-items: center; justify-content: center; padding: 1rem; }
  .modal { background: ${COLORS.card}; border: 1px solid ${COLORS.border}; border-radius: 18px; padding: 2rem; width: 100%; max-width: 520px; }
  .modal h2 { font-family: 'Bebas Neue', sans-serif; font-size: 1.7rem; letter-spacing: 3px; margin-bottom: 1.5rem; }
  .modal h2 span { color: ${COLORS.accent}; }
  .form-group { margin-bottom: 1.1rem; }
  .form-group label { display: block; font-size: 0.8rem; font-weight: 600; letter-spacing: 1px; color: ${COLORS.muted}; text-transform: uppercase; margin-bottom: 0.5rem; }
  .form-group input, .form-group textarea, .form-group select { width: 100%; background: ${COLORS.surface}; border: 1px solid ${COLORS.border}; color: ${COLORS.text}; border-radius: 9px; padding: 0.75rem 1rem; font-family: 'DM Sans', sans-serif; font-size: 0.9rem; outline: none; transition: border-color 0.2s; }
  .form-group input:focus, .form-group textarea:focus, .form-group select:focus { border-color: ${COLORS.accent}; }
  .form-group textarea { resize: vertical; min-height: 90px; }
  .form-group select option { background: ${COLORS.card}; }
  .modal-actions { display: flex; gap: 0.75rem; margin-top: 1.5rem; }
  .btn-cancel { flex: 1; background: transparent; border: 1px solid ${COLORS.border}; color: ${COLORS.muted}; padding: 0.75rem; border-radius: 9px; font-family: 'DM Sans', sans-serif; font-size: 0.9rem; cursor: pointer; transition: all 0.2s; }
  .btn-cancel:hover { border-color: ${COLORS.accent}; color: ${COLORS.text}; }
  .btn-submit { flex: 2; background: linear-gradient(135deg, ${COLORS.accent}, #e8552a); color: white; border: none; padding: 0.75rem; border-radius: 9px; font-family: 'DM Sans', sans-serif; font-size: 0.9rem; font-weight: 600; cursor: pointer; transition: all 0.2s; }
  .btn-submit:hover { opacity: 0.9; transform: translateY(-1px); }

  /* TABS WITHIN PAGES */
  .filter-bar { display: flex; gap: 0.5rem; margin-bottom: 2rem; flex-wrap: wrap; }
  .filter-btn { background: ${COLORS.surface}; border: 1px solid ${COLORS.border}; color: ${COLORS.muted}; padding: 0.45rem 1.1rem; border-radius: 999px; font-size: 0.82rem; font-weight: 500; cursor: pointer; transition: all 0.2s; font-family: 'DM Sans', sans-serif; }
  .filter-btn.active { background: rgba(255,107,53,0.15); border-color: rgba(255,107,53,0.4); color: ${COLORS.accent}; }
  .filter-btn:hover { border-color: ${COLORS.accent}; color: ${COLORS.accent}; }

  /* SEARCH */
  .search-bar { position: relative; margin-bottom: 1.5rem; }
  .search-bar input { width: 100%; background: ${COLORS.surface}; border: 1px solid ${COLORS.border}; color: ${COLORS.text}; border-radius: 10px; padding: 0.8rem 1rem 0.8rem 2.75rem; font-family: 'DM Sans', sans-serif; font-size: 0.9rem; outline: none; transition: border-color 0.2s; }
  .search-bar input:focus { border-color: ${COLORS.accent}; }
  .search-icon { position: absolute; left: 0.9rem; top: 50%; transform: translateY(-50%); color: ${COLORS.muted}; font-size: 1rem; }

  /* EMPTY STATE */
  .empty { text-align: center; padding: 4rem 2rem; color: ${COLORS.muted}; }
  .empty-icon { font-size: 2.5rem; margin-bottom: 1rem; }
  .empty h3 { font-size: 1rem; font-weight: 600; color: ${COLORS.text}; margin-bottom: 0.5rem; }

  /* TOAST */
  .toast { position: fixed; bottom: 2rem; right: 2rem; background: ${COLORS.green}; color: #0A0A0F; padding: 0.85rem 1.5rem; border-radius: 10px; font-weight: 600; font-size: 0.9rem; z-index: 999; animation: slideUp 0.3s ease; }
  @keyframes slideUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }

  @media (max-width: 640px) {
    .nav-tabs { display: none; }
    .stats { flex-wrap: wrap; }
    .stat { flex: 1 1 50%; }
    .grid-3, .grid-2 { grid-template-columns: 1fr; }
  }
`;

const INITIAL_EVENTS = [
  { id: 1, title: "Regional Youth Summit 2026", desc: "A gathering of youth leaders from across Mindanao to discuss community development and policy advocacy.", category: "Summit", org: "MSU Youth Council", date: "Jun 14, 2026", joined: false, avatar: "馃帗", color: "#FF6B35" },
  { id: 2, title: "Sining at Kilos: Arts for Change", desc: "A cultural performance night combining traditional Filipino arts with modern advocacy storytelling.", category: "Cultural", org: "Sining Ambayoka", date: "Jun 28, 2026", joined: false, avatar: "馃幁", color: "#F5C842" },
  { id: 3, title: "Tech for Good Hackathon", desc: "Build digital solutions that address real community problems. Open to all IS and CS students.", category: "Tech", org: "MSU ICTSO", date: "Jul 5, 2026", joined: false, avatar: "馃捇", color: "#2ECC8A" },
  { id: 4, title: "Kabataan Kontra Droga Forum", desc: "A youth-led forum on drug prevention, mental health, and community support systems in Lanao.", category: "Forum", org: "BAYAN Youth", date: "Jul 19, 2026", joined: false, avatar: "馃尶", color: "#9B8FFF" },
];

const ORGS = [
  { id: 1, name: "MSU Youth Council", desc: "The official youth representative body of Mindanao State University 鈥� Main Campus.", icon: "馃帗", bg: "rgba(255,107,53,0.1)", tags: ["Leadership", "Advocacy", "Campus"] },
  { id: 2, name: "Sining Ambayoka 鈥� CCP", desc: "Cultural performing arts group affiliated with the Cultural Center of the Philippines.", icon: "馃幁", bg: "rgba(245,200,66,0.1)", tags: ["Arts", "Culture", "Heritage"] },
  { id: 3, name: "BAYAN Youth Mindanao", desc: "Grassroots youth network focused on community organizing, rights, and social welfare.", icon: "鉁�", bg: "rgba(46,204,138,0.1)", tags: ["Organizing", "Rights", "Welfare"] },
  { id: 4, name: "MSU Tech Advocates", desc: "Student-led tech community bridging digital literacy and community development.", icon: "馃捇", bg: "rgba(155,143,255,0.1)", tags: ["Tech", "Digital", "Education"] },
];

const RESOURCES = [
  { id: 1, title: "Youth Advocacy Starter Kit", desc: "Templates, guides, and toolkits for first-time advocates.", icon: "馃摝", type: "Toolkit" },
  { id: 2, title: "Community Event Planning Guide", desc: "Step-by-step guide to organizing impactful community events.", icon: "馃搵", type: "Guide" },
  { id: 3, title: "Grant Writing for Youth Orgs", desc: "How to write winning grant proposals for youth-led projects.", icon: "馃摑", type: "Template" },
  { id: 4, title: "Social Media for Advocacy", desc: "Best practices for using digital platforms to amplify your cause.", icon: "馃摫", type: "Guide" },
  { id: 5, title: "Filipino Youth Rights Handbook", desc: "Know your rights as a Filipino youth 鈥� legal reference guide.", icon: "鈿栵笍", type: "Reference" },
];

const CATS = ["All", "Summit", "Cultural", "Tech", "Forum", "Workshop"];

export default function App() {
  const [page, setPage] = useState("home");
  const [events, setEvents] = useState(INITIAL_EVENTS);
  const [filter, setFilter] = useState("All");
  const [search, setSearch] = useState("");
  const [showModal, setShowModal] = useState(false);
  const [toast, setToast] = useState(null);
  const [form, setForm] = useState({ title: "", desc: "", category: "Summit", org: "", date: "" });

  const showToast = (msg) => {
    setToast(msg);
    setTimeout(() => setToast(null), 3000);
  };

  const handleJoin = (id) => {
    setEvents(prev => prev.map(e => e.id === id ? { ...e, joined: !e.joined } : e));
    const ev = events.find(e => e.id === id);
    showToast(ev.joined ? "Left event." : `You joined "${ev.title}"! 馃帀`);
  };

  const handlePost = () => {
    if (!form.title || !form.desc || !form.org || !form.date) return;
    const avatars = { Summit: "馃帗", Cultural: "馃幁", Tech: "馃捇", Forum: "鉁�", Workshop: "馃洜锔�" };
    const cols = { Summit: "#FF6B35", Cultural: "#F5C842", Tech: "#2ECC8A", Forum: "#9B8FFF", Workshop: "#60C0FF" };
    setEvents(prev => [{ id: Date.now(), ...form, joined: false, avatar: avatars[form.category] || "馃搶", color: cols[form.category] || "#FF6B35" }, ...prev]);
    setShowModal(false);
    setForm({ title: "", desc: "", category: "Summit", org: "", date: "" });
    showToast("Event posted successfully! 馃殌");
  };

  const filtered = events.filter(e =>
    (filter === "All" || e.category === filter) &&
    (e.title.toLowerCase().includes(search.toLowerCase()) || e.org.toLowerCase().includes(search.toLowerCase()))
  );

  return (
    <>
      <style>{style}</style>
      <div className="platform">
        {/* NAV */}
        <nav className="nav">
          <div className="nav-logo">YOUTHLINK PH</div>
          <div className="nav-tabs">
            {["home", "events", "organizations", "resources"].map(p => (
              <button key={p} className={`nav-tab${page === p ? " active" : ""}`} onClick={() => setPage(p)}>
                {p.charAt(0).toUpperCase() + p.slice(1)}
              </button>
            ))}
          </div>
          <button className="nav-btn" onClick={() => { setPage("events"); setShowModal(true); }}>+ Post Event</button>
        </nav>

        {/* HOME PAGE */}
        {page === "home" && (
          <>
            <div className="hero">
              <div className="hero-tag">馃嚨馃嚟 For Filipino Youth, By Filipino Youth</div>
              <h1>CONNECT.<br /><span>ADVOCATE.</span><br />RISE.</h1>
              <p>YouthLink PH is the platform where young leaders, artists, and advocates from across Mindanao come together to organize, share, and create change.</p>
              <div className="hero-actions">
                <button className="btn-primary" onClick={() => setPage("events")}>Explore Events</button>
                <button className="btn-ghost" onClick={() => setPage("organizations")}>Find Organizations</button>
              </div>
           [YouthAdvocacyPlatform.jsx.txt](https://github.com/user-attachments/files/28194500/YouthAdvocacyPlatform.jsx.txt)
 </div>
            <div className="stats">
              {[["240+", "Youth Members"], ["18", "Organizations"], ["52", "Events Held"], ["12", "Cities Reached"]].map(([num, label]) => (
                <div className="stat" key={label}>
                  <div className="stat-num">{num}</div>
                  <div className="stat-label">{label}</div>
                </div>
              ))}
            </div>
            <div className="main">
              {/* UPCOMING */}
              <div className="section-header">
                <div className="section-title">UPCOMING <span>EVENTS</span></div>
                <button className="filter-btn active" onClick={() => setPage("events")}>View All 鈫�</button>
              </div>
              <div className="grid grid-3" style={{ marginBottom: "3rem" }}>
                {INITIAL_EVENTS.slice(0, 3).map(ev => (
                  <EventCard key={ev.id} ev={ev} onJoin={handleJoin} />
                ))}
              </div>
              {/* FEATURED ORGS */}
              <div className="section-header">
                <div className="secti
