#!/usr/bin/env python3
"""
ScanLead - SaaS Prototype
Carte digitale intelligente avec suivi QR/NFC puissant + capture de prospects
Priorité : Stats détaillées + Récupération de données prospects pour recontact
"""

import streamlit as st
import sqlite3
import pandas as pd
from datetime import datetime, timedelta
import random
import io
import base64
import qrcode
from PIL import Image, ImageDraw, ImageFont
import plotly.express as px
import plotly.graph_objects as go
from urllib.parse import urlencode

# ====================== CONFIG ======================
st.set_page_config(
    page_title="ScanLead • Suivi QR & Leads",
    page_icon="📊",
    layout="wide",
    initial_sidebar_state="expanded"
)

# Custom CSS - Style moderne type Blinq / SaaS pro
st.markdown("""
<style>
    .main-header {
        background: linear-gradient(90deg, #1E3A8A 0%, #3B82F6 100%);
        color: white;
        padding: 1.5rem 2rem;
        border-radius: 16px;
        margin-bottom: 2rem;
        box-shadow: 0 4px 20px rgba(30, 58, 138, 0.3);
    }
    .metric-card {
        background: white;
        border-radius: 12px;
        padding: 1.25rem;
        box-shadow: 0 2px 8px rgba(0,0,0,0.08);
        border: 1px solid #E5E7EB;
    }
    .profile-card {
        background: white;
        border-radius: 16px;
        padding: 2rem;
        box-shadow: 0 4px 20px rgba(0,0,0,0.1);
        border: 1px solid #E5E7EB;
    }
    .public-profile {
        max-width: 520px;
        margin: 0 auto;
        background: white;
        border-radius: 20px;
        padding: 2.5rem 2rem;
        box-shadow: 0 10px 40px rgba(0,0,0,0.12);
        border: 1px solid #E5E7EB;
    }
    .lead-row {
        background: #F8FAFC;
        border-radius: 8px;
        padding: 0.75rem 1rem;
        margin-bottom: 0.5rem;
        border-left: 4px solid #3B82F6;
    }
    .stButton>button {
        border-radius: 10px;
        font-weight: 600;
    }
    .section-title {
        font-size: 1.35rem;
        font-weight: 700;
        color: #1E3A8A;
        margin-bottom: 1rem;
        padding-bottom: 0.5rem;
        border-bottom: 3px solid #3B82F6;
    }
    .stat-number {
        font-size: 2.1rem;
        font-weight: 800;
        color: #1E3A8A;
    }
    .small-text {
        font-size: 0.85rem;
        color: #64748B;
    }
</style>
""", unsafe_allow_html=True)

# ====================== DATABASE ======================
DB_PATH = "/home/workdir/artifacts/scanlead.db"

def get_db_connection():
    conn = sqlite3.connect(DB_PATH, check_same_thread=False)
    conn.row_factory = sqlite3.Row
    return conn

def init_database():
    conn = get_db_connection()
    cursor = conn.cursor()
    
    # Users
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            email TEXT UNIQUE NOT NULL,
            name TEXT NOT NULL,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    """)
    
    # Profiles
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS profiles (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            user_id INTEGER NOT NULL,
            full_name TEXT NOT NULL,
            title TEXT,
            company TEXT,
            bio TEXT,
            email TEXT,
            phone TEXT,
            website TEXT,
            linkedin TEXT,
            photo_base64 TEXT,
            qr_slug TEXT UNIQUE,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            FOREIGN KEY (user_id) REFERENCES users (id)
        )
    """)
    
    # Scans (visites QR/NFC)
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS scans (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            profile_id INTEGER NOT NULL,
            timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            ip_address TEXT,
            user_agent TEXT,
            device_type TEXT,
            location TEXT,
            referrer TEXT,
            FOREIGN KEY (profile_id) REFERENCES profiles (id)
        )
    """)
    
    # Leads (prospects capturés)
    cursor.execute("""
        CREATE TABLE IF NOT EXISTS leads (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            profile_id INTEGER NOT NULL,
            scan_id INTEGER,
            prospect_name TEXT NOT NULL,
            prospect_email TEXT NOT NULL,
            prospect_company TEXT,
            prospect_phone TEXT,
            message TEXT,
            timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
            status TEXT DEFAULT 'Nouveau',
            notes TEXT,
            contacted_at TIMESTAMP,
            FOREIGN KEY (profile_id) REFERENCES profiles (id),
            FOREIGN KEY (scan_id) REFERENCES scans (id)
        )
    """)
    
    conn.commit()
    return conn

def create_demo_data(conn):
    cursor = conn.cursor()
    
    # Demo user
    cursor.execute("SELECT id FROM users WHERE email = ?", ("demo@scanlead.fr",))
    user = cursor.fetchone()
    if not user:
        cursor.execute("""
            INSERT INTO users (email, name) VALUES (?, ?)
        """, ("demo@scanlead.fr", "Alexandre Moreau"))
        user_id = cursor.lastrowid
    else:
        user_id = user["id"]
    
    # Demo profile
    cursor.execute("SELECT id FROM profiles WHERE user_id = ?", (user_id,))
    profile = cursor.fetchone()
    
    if not profile:
        default_photo = create_default_avatar()
        slug = "alexandre-moreau"
        cursor.execute("""
            INSERT INTO profiles (user_id, full_name, title, company, bio, email, phone, website, linkedin, photo_base64, qr_slug)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
        """, (
            user_id,
            "Alexandre Moreau",
            "Fondateur & CEO",
            "ScanLead",
            "Expert en transformation digitale et growth hacking. J'aide les entreprises à convertir leurs contacts physiques en leads qualifiés grâce au tracking intelligent.",
            "alex@scanlead.fr",
            "+33 6 12 34 56 78",
            "https://scanlead.fr",
            "https://linkedin.com/in/alexandremoreau",
            default_photo,
            slug
        ))
        profile_id = cursor.lastrowid
        
        # Ajouter des scans et leads de démo
        add_demo_scans_and_leads(conn, profile_id)
    else:
        profile_id = profile["id"]
    
    conn.commit()
    return user_id, profile_id

def create_default_avatar():
    """Crée un avatar par défaut simple"""
    img = Image.new('RGB', (300, 300), color=(30, 58, 138))
    draw = ImageDraw.Draw(img)
    # Cercle blanc
    draw.ellipse([50, 50, 250, 250], fill=(255, 255, 255))
    # Initiales
    try:
        font = ImageFont.truetype("/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf", 80)
    except:
        font = ImageFont.load_default()
    draw.text((150, 140), "AM", fill=(30, 58, 138), font=font, anchor="mm")
    
    buffered = io.BytesIO()
    img.save(buffered, format="PNG")
    return base64.b64encode(buffered.getvalue()).decode()

def add_demo_scans_and_leads(conn, profile_id):
    cursor = conn.cursor()
    devices = ["iPhone 15 (iOS)", "Samsung Galaxy (Android)", "MacBook Pro (Desktop)", "iPad Pro", "Google Pixel (Android)"]
    locations = [
        "Paris, France", "Lyon, France", "Bordeaux, France", "New York, USA",
        "Londres, UK", "Berlin, Allemagne", "Madrid, Espagne", "Bruxelles, Belgique",
        "Genève, Suisse", "Montréal, Canada"
    ]
    
    # Générer ~25 scans sur les 3 dernières semaines
    base_date = datetime.now() - timedelta(days=21)
    for i in range(25):
        days_ago = random.randint(0, 20)
        hours_ago = random.randint(8, 20)
        ts = base_date + timedelta(days=days_ago, hours=hours_ago)
        
        device = random.choice(devices)
        location = random.choice(locations)
        ip = f"82.{random.randint(10,250)}.{random.randint(10,250)}.{random.randint(10,250)}"
        
        cursor.execute("""
            INSERT INTO scans (profile_id, timestamp, ip_address, user_agent, device_type, location, referrer)
            VALUES (?, ?, ?, ?, ?, ?, ?)
        """, (profile_id, ts, ip, "Mozilla/5.0", device, location, "Direct / QR Code"))
    
    # Quelques leads capturés (environ 40% des scans)
    cursor.execute("SELECT id FROM scans WHERE profile_id = ? ORDER BY timestamp DESC LIMIT 12", (profile_id,))
    scan_ids = [row["id"] for row in cursor.fetchall()]
    
    prospects = [
        ("Marie Laurent", "marie.laurent@techcorp.fr", "TechCorp", "+33 6 98 76 54 32", "Intéressée par une démo pour son équipe commerciale"),
        ("Thomas Bernard", "thomas.bernard@startup.io", "InnovStart", "+33 7 11 22 33 44", "Vu à l'événement BNI - veut en savoir plus sur le tracking"),
        ("Sophie Dubois", "sophie.dubois@agence.fr", "Agence Digitale", "+33 6 55 44 33 22", "Demande un devis pour 50 cartes NFC"),
        ("Julien Moreau", "julien.moreau@finance.com", "Finance Plus", "+33 6 77 88 99 00", "Curieux du ROI du tracking QR"),
        ("Camille Petit", "camille.petit@retail.fr", "Retail Group", "+33 6 12 34 56 78", "Veut tester pour ses points de vente"),
    ]
    
    for i, (name, email, company, phone, msg) in enumerate(prospects):
        if i < len(scan_ids):
            scan_id = scan_ids[i]
            status = random.choice(["Nouveau", "Nouveau", "En cours", "Contacté"])
            cursor.execute("""
                INSERT INTO leads (profile_id, scan_id, prospect_name, prospect_email, prospect_company, prospect_phone, message, status, timestamp)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
            """, (profile_id, scan_id, name, email, company, phone, msg, status, datetime.now() - timedelta(days=random.randint(0, 18))))
    
    conn.commit()

# ====================== HELPERS ======================
def get_profile(conn, profile_id):
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM profiles WHERE id = ?", (profile_id,))
    return cursor.fetchone()

def get_scans_df(conn, profile_id):
    query = """
        SELECT timestamp, device_type, location, ip_address 
        FROM scans 
        WHERE profile_id = ? 
        ORDER BY timestamp DESC
    """
    df = pd.read_sql_query(query, conn, params=(profile_id,))
    if not df.empty:
        df['timestamp'] = pd.to_datetime(df['timestamp'])
        df['date'] = df['timestamp'].dt.date
    return df

def get_leads_df(conn, profile_id):
    query = """
        SELECT id, timestamp, prospect_name, prospect_email, prospect_company, 
               prospect_phone, message, status, notes, contacted_at
        FROM leads 
        WHERE profile_id = ? 
        ORDER BY timestamp DESC
    """
    df = pd.read_sql_query(query, conn, params=(profile_id,))
    if not df.empty:
        df['timestamp'] = pd.to_datetime(df['timestamp'])
    return df

def generate_qr_code(url: str, size: int = 280) -> Image.Image:
    qr = qrcode.QRCode(
        version=1,
        error_correction=qrcode.constants.ERROR_CORRECT_H,
        box_size=10,
        border=2,
    )
    qr.add_data(url)
    qr.make(fit=True)
    img = qr.make_image(fill_color="#1E3A8A", back_color="white").convert("RGB")
    
    # Ajouter un petit logo au centre (optionnel)
    img = img.resize((size, size), Image.LANCZOS)
    return img

def log_scan(conn, profile_id, device_type=None, location=None):
    cursor = conn.cursor()
    devices = ["iPhone 15 (iOS)", "Samsung Galaxy (Android)", "MacBook Pro", "iPad", "Desktop Windows"]
    locations = ["Paris, France", "Lyon, France", "Bordeaux, France", "New York, USA", "Londres, UK", 
                 "Berlin, Allemagne", "Madrid, Espagne", "Bruxelles, Belgique"]
    
    if device_type is None:
        device_type = random.choice(devices)
    if location is None:
        location = random.choice(locations)
    
    cursor.execute("""
        INSERT INTO scans (profile_id, ip_address, user_agent, device_type, location, referrer)
        VALUES (?, ?, ?, ?, ?, ?)
    """, (profile_id, "82.45.123.67", "Mozilla/5.0 (ScanLead Demo)", device_type, location, "QR Code / NFC"))
    conn.commit()
    return cursor.lastrowid

def create_lead(conn, profile_id, scan_id, name, email, company, phone, message):
    cursor = conn.cursor()
    cursor.execute("""
        INSERT INTO leads (profile_id, scan_id, prospect_name, prospect_email, prospect_company, 
                          prospect_phone, message, status)
        VALUES (?, ?, ?, ?, ?, ?, ?, 'Nouveau')
    """, (profile_id, scan_id, name, email, company, phone, message))
    conn.commit()
    return cursor.lastrowid

def update_lead_status(conn, lead_id, new_status, notes=None):
    cursor = conn.cursor()
    if new_status == "Contacté":
        cursor.execute("""
            UPDATE leads SET status = ?, contacted_at = CURRENT_TIMESTAMP, notes = ?
            WHERE id = ?
        """, (new_status, notes, lead_id))
    else:
        cursor.execute("""
            UPDATE leads SET status = ?, notes = ?
            WHERE id = ?
        """, (new_status, notes, lead_id))
    conn.commit()

# ====================== UI COMPONENTS ======================
def render_header():
    st.markdown("""
    <div class="main-header">
        <div style="display: flex; align-items: center; gap: 1rem;">
            <div style="font-size: 2.8rem;">📊</div>
            <div>
                <h1 style="margin:0; font-size: 2.1rem; font-weight: 800;">ScanLead</h1>
                <p style="margin:0; opacity: 0.95; font-size: 1.05rem;">Suivi intelligent QR/NFC • Capture de prospects • Analytics puissantes</p>
            </div>
        </div>
    </div>
    """, unsafe_allow_html=True)

def render_profile_editor(conn, profile_id):
    st.markdown('<div class="section-title">✏️ Modifier mon profil digital</div>', unsafe_allow_html=True)
    
    profile = get_profile(conn, profile_id)
    
    col1, col2 = st.columns([2, 1])
    
    with col1:
        with st.form("profile_form", clear_on_submit=False):
            full_name = st.text_input("Nom complet", value=profile["full_name"])
            title = st.text_input("Poste / Titre", value=profile["title"] or "")
            company = st.text_input("Entreprise", value=profile["company"] or "")
            
            bio = st.text_area("Bio / Description", value=profile["bio"] or "", height=120,
                              placeholder="Décrivez ce que vous faites et pourquoi les gens devraient vous contacter...")
            
            col_a, col_b = st.columns(2)
            with col_a:
                email = st.text_input("Email professionnel", value=profile["email"] or "")
                phone = st.text_input("Téléphone", value=profile["phone"] or "")
            with col_b:
                website = st.text_input("Site web", value=profile["website"] or "")
                linkedin = st.text_input("LinkedIn", value=profile["linkedin"] or "")
            
            submitted = st.form_submit_button("💾 Sauvegarder les modifications", use_container_width=True, type="primary")
            
            if submitted:
                cursor = conn.cursor()
                cursor.execute("""
                    UPDATE profiles SET 
                        full_name = ?, title = ?, company = ?, bio = ?, 
                        email = ?, phone = ?, website = ?, linkedin = ?,
                        updated_at = CURRENT_TIMESTAMP
                    WHERE id = ?
                """, (full_name, title, company, bio, email, phone, website, linkedin, profile_id))
                conn.commit()
                st.success("✅ Profil mis à jour avec succès !")
                st.rerun()
    
    with col2:
        st.markdown("**Photo de profil**")
        current_photo_b64 = profile["photo_base64"]
        
        if current_photo_b64:
            st.image(f"data:image/png;base64,{current_photo_b64}", width=220, caption="Photo actuelle")
        
        uploaded_file = st.file_uploader("Changer la photo", type=["png", "jpg", "jpeg"], label_visibility="collapsed")
        
        if uploaded_file:
            try:
                img = Image.open(uploaded_file).convert("RGB")
                img.thumbnail((400, 400))
                
                buffered = io.BytesIO()
                img.save(buffered, format="PNG")
                new_b64 = base64.b64encode(buffered.getvalue()).decode()
                
                cursor = conn.cursor()
                cursor.execute("UPDATE profiles SET photo_base64 = ? WHERE id = ?", (new_b64, profile_id))
                conn.commit()
                st.success("📸 Photo mise à jour !")
                st.rerun()
            except Exception as e:
                st.error(f"Erreur lors du traitement de l'image : {e}")

def render_share_section(conn, profile_id):
    st.markdown('<div class="section-title">🔗 Partager mon QR Code & Lien</div>', unsafe_allow_html=True)
    
    profile = get_profile(conn, profile_id)
    slug = profile["qr_slug"] or f"profile-{profile_id}"
    
    # Lien public simulé
    public_url = f"https://scanlead.app/p/{slug}"
    
    col1, col2 = st.columns([1.1, 1])
    
    with col1:
        st.markdown("### Lien public (à mettre sur votre carte)")
        st.code(public_url, language=None)
        
        st.caption("Ce lien est dynamique : vous pouvez changer votre profil à tout moment sans réimprimer la carte.")
        
        # QR Code
        st.markdown("### Votre QR Code (prêt à imprimer)")
        qr_img = generate_qr_code(public_url, size=260)
        
        buf = io.BytesIO()
        qr_img.save(buf, format="PNG")
        qr_bytes = buf.getvalue()
        
        st.image(qr_img, caption="Scannez-moi pour accéder à mon profil", width=260)
        
        st.download_button(
            label="📥 Télécharger le QR Code (PNG)",
            data=qr_bytes,
            file_name=f"qr_scanlead_{slug}.png",
            mime="image/png",
            use_container_width=True
        )
        
        st.info("💡 **Astuce NFC** : Collez ce même lien sur une puce NFC. Le tap fonctionnera exactement comme le scan QR.")
    
    with col2:
        st.markdown("### Tester comme un prospect")
        
        st.markdown("**1. Simuler une visite anonyme** (ajoute un scan dans vos stats)")
        if st.button("👀 Simuler un scan QR / NFC", use_container_width=True, type="secondary"):
            log_scan(conn, profile_id)
            st.success("✅ Scan enregistré dans votre tableau de bord !")
            st.rerun()
        
        st.divider()
        
        st.markdown("**2. Aperçu de la page que voient vos prospects**")
        with st.expander("👁️ Ouvrir l'aperçu de la page publique", expanded=False):
            render_public_profile(conn, profile_id, is_preview=True)

def render_public_profile(conn, profile_id, is_preview=False):
    profile = get_profile(conn, profile_id)
    
    if is_preview:
        st.markdown("---")
        st.caption("**Ceci est exactement ce que voit une personne qui scanne votre QR code**")
    
    # Carte publique propre
    with st.container():
        col_photo, col_info = st.columns([1, 2.2])
        
        with col_photo:
            if profile["photo_base64"]:
                st.image(f"data:image/png;base64,{profile['photo_base64']}", width=160)
            else:
                st.image("https://via.placeholder.com/160x160/1E3A8A/FFFFFF?text=Photo", width=160)
        
        with col_info:
            st.markdown(f"### {profile['full_name']}")
            if profile['title'] or profile['company']:
                st.markdown(f"**{profile['title']}** chez **{profile['company']}**")
            if profile['bio']:
                st.markdown(profile['bio'])
        
        st.divider()
        
        # Boutons de contact rapides
        contact_cols = st.columns(4)
        if profile['email']:
            contact_cols[0].link_button("✉️ Email", f"mailto:{profile['email']}")
        if profile['phone']:
            contact_cols[1].link_button("📞 Appeler", f"tel:{profile['phone']}")
        if profile['website']:
            contact_cols[2].link_button("🌐 Site web", profile['website'])
        if profile['linkedin']:
            contact_cols[3].link_button("💼 LinkedIn", profile['linkedin'])
        
        st.divider()
        
        # Formulaire de capture de prospect (LE coeur du produit)
        st.markdown("#### 🤝 Se connecter avec moi / Laisser mes coordonnées")
        st.caption("Remplissez ce formulaire pour que je puisse vous recontacter personnellement.")
        
        with st.form(f"lead_form_{profile_id}", clear_on_submit=True):
            c1, c2 = st.columns(2)
            with c1:
                prospect_name = st.text_input("Votre nom complet *", placeholder="Jean Dupont")
                prospect_email = st.text_input("Votre email *", placeholder="jean@entreprise.fr")
            with c2:
                prospect_company = st.text_input("Votre entreprise", placeholder="Entreprise SAS")
                prospect_phone = st.text_input("Votre téléphone", placeholder="+33 6 XX XX XX XX")
            
            message = st.text_area("Message / Raison du contact", 
                                   placeholder="J'ai scanné votre carte lors de l'événement X et je suis intéressé par...",
                                   height=90)
            
            submitted = st.form_submit_button("✅ Envoyer mes coordonnées", use_container_width=True, type="primary")
            
            if submitted:
                if not prospect_name or not prospect_email:
                    st.error("Le nom et l'email sont obligatoires.")
                else:
                    # Log un scan + créer le lead
                    scan_id = log_scan(conn, profile_id, device_type="Formulaire Web", location="Depuis la page publique")
                    create_lead(conn, profile_id, scan_id, prospect_name, prospect_email, 
                               prospect_company, prospect_phone, message)
                    st.success("🎉 Merci ! Vos coordonnées ont bien été enregistrées. Je vous recontacte très rapidement.")
                    st.balloons()
                    if is_preview:
                        st.info("Dans la vraie version SaaS, vous seriez redirigé vers une page de remerciement personnalisée.")

def render_dashboard(conn, profile_id):
    st.markdown('<div class="section-title">📈 Tableau de bord Analytics</div>', unsafe_allow_html=True)
    
    scans_df = get_scans_df(conn, profile_id)
    leads_df = get_leads_df(conn, profile_id)
    
    total_scans = len(scans_df)
    unique_visitors = scans_df['ip_address'].nunique() if not scans_df.empty else 0
    total_leads = len(leads_df)
    conversion_rate = round((total_leads / total_scans * 100), 1) if total_scans > 0 else 0
    
    # Métriques principales
    m1, m2, m3, m4 = st.columns(4)
    with m1:
        st.metric("Scans QR/NFC totaux", total_scans, delta="+3 aujourd'hui" if total_scans > 5 else None)
    with m2:
        st.metric("Visiteurs uniques", unique_visitors)
    with m3:
        st.metric("Prospects capturés", total_leads, delta=f"+{len(leads_df[leads_df['timestamp'] > (datetime.now() - timedelta(days=7))])} cette semaine" if not leads_df.empty else None)
    with m4:
        st.metric("Taux de conversion", f"{conversion_rate}%", 
                 help="Pourcentage de scans qui ont donné un lead via le formulaire")
    
    st.divider()
    
    if total_scans == 0:
        st.info("Aucun scan pour le moment. Utilisez la section 'Partager' pour simuler des visites.")
        return
    
    # Graphiques
    tab1, tab2, tab3 = st.tabs(["📅 Évolution dans le temps", "📱 Appareils & Lieux", "📋 Activité récente"])
    
    with tab1:
        # Scans par jour
        daily = scans_df.groupby('date').size().reset_index(name='scans')
        daily['date'] = pd.to_datetime(daily['date'])
        
        fig = px.line(daily, x='date', y='scans', 
                      title="Scans par jour (dernières semaines)",
                      markers=True, line_shape="spline")
        fig.update_traces(line_color="#3B82F6", marker=dict(size=8))
        fig.update_layout(height=320, margin=dict(l=20, r=20, t=40, b=20))
        st.plotly_chart(fig, use_container_width=True)
        
        # Leads par jour si disponibles
        if not leads_df.empty:
            leads_daily = leads_df.groupby(leads_df['timestamp'].dt.date).size().reset_index(name='leads')
            leads_daily.columns = ['date', 'leads']
            leads_daily['date'] = pd.to_datetime(leads_daily['date'])
            
            fig2 = px.bar(leads_daily, x='date', y='leads', title="Leads capturés par jour",
                         color_discrete_sequence=["#10B981"])
            fig2.update_layout(height=260, margin=dict(l=20, r=20, t=30, b=20))
            st.plotly_chart(fig2, use_container_width=True)
    
    with tab2:
        c1, c2 = st.columns(2)
        
        with c1:
            # Appareils
            device_counts = scans_df['device_type'].value_counts().reset_index()
            device_counts.columns = ['Appareil', 'Scans']
            fig = px.pie(device_counts, values='Scans', names='Appareil', 
                        title="Répartition par type d'appareil",
                        color_discrete_sequence=px.colors.qualitative.Set3)
            fig.update_layout(height=320)
            st.plotly_chart(fig, use_container_width=True)
        
        with c2:
            # Lieux
            loc_counts = scans_df['location'].value_counts().head(8).reset_index()
            loc_counts.columns = ['Lieu', 'Scans']
            fig = px.bar(loc_counts, x='Scans', y='Lieu', orientation='h',
                        title="Top lieux de scan",
                        color_discrete_sequence=["#6366F1"])
            fig.update_layout(height=320, yaxis={'categoryorder':'total ascending'})
            st.plotly_chart(fig, use_container_width=True)
    
    with tab3:
        st.markdown("**Derniers scans**")
        recent_scans = scans_df.head(8)
        if not recent_scans.empty:
            st.dataframe(
                recent_scans[['timestamp', 'device_type', 'location']].rename(columns={
                    'timestamp': 'Date & Heure',
                    'device_type': 'Appareil',
                    'location': 'Lieu'
                }),
                use_container_width=True,
                hide_index=True
            )
        else:
            st.info("Aucun scan récent.")

def render_leads_management(conn, profile_id):
    st.markdown('<div class="section-title">👥 Gestion des Prospects (Leads)</div>', unsafe_allow_html=True)
    st.caption("Ici vous retrouvez toutes les personnes qui ont scanné votre QR et laissé leurs coordonnées. Prêt à recontacter !")
    
    leads_df = get_leads_df(conn, profile_id)
    
    if leads_df.empty:
        st.info("Aucun prospect pour le moment. Utilisez l'aperçu public pour tester le formulaire de capture.")
        return
    
    # Filtres
    col_f1, col_f2, col_f3 = st.columns([2, 1.5, 1.5])
    with col_f1:
        search = st.text_input("🔍 Rechercher par nom ou email", placeholder="Tapez un nom...")
    with col_f2:
        status_filter = st.selectbox("Filtrer par statut", ["Tous", "Nouveau", "En cours", "Contacté", "Archivé"])
    with col_f3:
        st.write("")
        if st.button("📤 Exporter en CSV", use_container_width=True):
            csv = leads_df.to_csv(index=False).encode('utf-8')
            st.download_button(
                label="Télécharger le fichier CSV",
                data=csv,
                file_name=f"leads_scanlead_{datetime.now().strftime('%Y%m%d')}.csv",
                mime="text/csv"
            )
    
    # Filtrage
    filtered = leads_df.copy()
    if search:
        filtered = filtered[
            filtered['prospect_name'].str.contains(search, case=False, na=False) |
            filtered['prospect_email'].str.contains(search, case=False, na=False)
        ]
    if status_filter != "Tous":
        filtered = filtered[filtered['status'] == status_filter]
    
    st.markdown(f"**{len(filtered)} prospect(s) affiché(s)**")
    
    # Tableau interactif des leads
    for idx, row in filtered.iterrows():
        with st.container():
            cols = st.columns([2.5, 2.2, 1.8, 1.5, 1.8, 1.2])
            
            with cols[0]:
                st.markdown(f"**{row['prospect_name']}**")
                st.caption(row['prospect_email'])
            with cols[1]:
                st.markdown(f"**{row['prospect_company'] or '—'}**")
                if row['prospect_phone']:
                    st.caption(row['prospect_phone'])
            with cols[2]:
                st.markdown(f"<span class='small-text'>{row['timestamp'].strftime('%d/%m/%Y %H:%M')}</span>", unsafe_allow_html=True)
            with cols[3]:
                status_color = {
                    "Nouveau": "🟢",
                    "En cours": "🟡",
                    "Contacté": "🔵",
                    "Archivé": "⚪"
                }.get(row['status'], "⚪")
                st.markdown(f"{status_color} {row['status']}")
            with cols[4]:
                if st.button("✏️ Modifier", key=f"edit_{row['id']}", use_container_width=True):
                    st.session_state[f"editing_lead_{row['id']}"] = True
            with cols[5]:
                if st.button("🗑️", key=f"del_{row['id']}", help="Supprimer"):
                    cursor = conn.cursor()
                    cursor.execute("DELETE FROM leads WHERE id = ?", (row['id'],))
                    conn.commit()
                    st.rerun()
            
            # Message + Notes
            if row['message']:
                st.caption(f"💬 *{row['message']}*")
            
            # Édition inline
            if st.session_state.get(f"editing_lead_{row['id']}", False):
                with st.form(f"edit_form_{row['id']}"):
                    new_status = st.selectbox("Statut", ["Nouveau", "En cours", "Contacté", "Archivé"], 
                                             index=["Nouveau", "En cours", "Contacté", "Archivé"].index(row['status']))
                    new_notes = st.text_area("Notes internes (pour votre suivi)", value=row['notes'] or "", height=80)
                    
                    c_save, c_cancel = st.columns(2)
                    with c_save:
                        if st.form_submit_button("💾 Enregistrer", use_container_width=True):
                            update_lead_status(conn, row['id'], new_status, new_notes)
                            st.session_state[f"editing_lead_{row['id']}"] = False
                            st.success("Modifications enregistrées !")
                            st.rerun()
                    with c_cancel:
                        if st.form_submit_button("Annuler", use_container_width=True):
                            st.session_state[f"editing_lead_{row['id']}"] = False
                            st.rerun()
            
            st.divider()

# ====================== MAIN APP ======================
def main():
    conn = init_database()
    user_id, profile_id = create_demo_data(conn)
    
    render_header()
    
    # Sidebar navigation
    with st.sidebar:
        st.markdown("### 👤 Connecté en tant que")
        st.markdown("**Alexandre Moreau**  \n`demo@scanlead.fr`")
        st.divider()
        
        menu = st.radio(
            "Navigation",
            ["Mon Profil", "Partager & QR Code", "Tableau de bord Stats", "Gestion des Prospects"],
            label_visibility="collapsed"
        )
        
        st.divider()
        st.caption("Prototype SaaS ScanLead v1.0")
        st.caption("Données persistantes • Simulez des scans pour tester")
        
        if st.button("🔄 Réinitialiser les données de démo", use_container_width=True):
            cursor = conn.cursor()
            cursor.execute("DELETE FROM scans WHERE profile_id = ?", (profile_id,))
            cursor.execute("DELETE FROM leads WHERE profile_id = ?", (profile_id,))
            add_demo_scans_and_leads(conn, profile_id)
            st.success("Données réinitialisées !")
            st.rerun()
    
    # Routing
    if menu == "Mon Profil":
        render_profile_editor(conn, profile_id)
    
    elif menu == "Partager & QR Code":
        render_share_section(conn, profile_id)
    
    elif menu == "Tableau de bord Stats":
        render_dashboard(conn, profile_id)
    
    elif menu == "Gestion des Prospects":
        render_leads_management(conn, profile_id)
    
    # Footer
    st.markdown("---")
    st.caption("ScanLead • Prototype fonctionnel • Les données sont stockées localement dans ce navigateur/serveur de démo • Prêt pour production avec backend réel (auth, multi-utilisateurs, paiement, etc.)")

if __name__ == "__main__":
    main()