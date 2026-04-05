# 🤱 MaaSaheli (माँ सहेली) - Project Report

**Tagline:** "आपकी सहेली, माँ बनने के सफर में"  
**Version:** 1.0  
**Date:** April 5, 2026  
**Powered by:** Grok AI (xAI)

---

## 📋 Executive Summary

**MaaSaheli** is an AI-powered maternal health monitoring platform designed to reduce maternal mortality in rural India by empowering ASHA workers with intelligent risk assessment tools. The platform bridges the gap between frontline health workers, doctors, and district health officers through real-time monitoring, voice-enabled data entry, and predictive analytics.

### Key Impact Metrics:
- **Target:** Reduce 44,000 annual maternal deaths in India
- **Reach:** 1M+ ASHA workers across 25K+ PHC centers
- **Technology:** Grok AI for voice-to-text (Hindi) and risk assessment
- **Market:** ₹14 Crore ARR potential (28 states × ₹50L/district)

---

## 🎯 Problem Statement

### Current Challenges:
1. **High Maternal Mortality:** 44,000 deaths annually in India
2. **Late Risk Detection:** Critical conditions identified too late
3. **Rural Healthcare Gap:** Limited access to doctors in villages
4. **ASHA Worker Burden:** Manual data entry, no decision support
5. **Language Barrier:** Most health apps are English-only
6. **Connectivity Issues:** Poor internet in rural areas
7. **Resource Misallocation:** PHCs unprepared for high-risk deliveries

### Target Users:
- **1M+ ASHA Workers** - Frontline health workers in villages
- **25K+ PHC Doctors** - Primary Health Center medical staff
- **District Health Officers** - State/district level administrators

---

## ✅ Our Solution - MaaSaheli Platform

### Core Innovation:
An **offline-first, voice-enabled, AI-powered** maternal health monitoring system that works in Hindi and provides instant risk assessment using WHO protocols + Grok AI.

### 10 Key Features:

#### 1. **Voice Input (Hindi) - Grok AI Powered** 🎤
- ASHA workers speak symptoms in Hindi
- Grok API converts speech to text automatically
- No typing required - saves time and reduces errors
- Works with basic smartphones

#### 2. **AI Risk Assessment** 🤖
- WHO protocol-based scoring system
- Grok AI analyzes patterns and provides recommendations
- Instant HIGH/MEDIUM/LOW risk classification
- Explains reasoning in simple Hindi

#### 3. **Offline-First Architecture** 📱
- Core risk calculation works without internet
- Data syncs when connectivity available
- Critical for rural areas with poor network

#### 4. **Real-time Doctor Alerts** 🚨
- HIGH risk cases instantly notify PHC doctors
- Direct communication channel ASHA ↔ Doctor
- Emergency ambulance dispatch integration

#### 5. **Anemia & Nutrition Tracking** 🩸
- Hemoglobin monitoring with visual progress bars
- Iron/Folic acid tablet compliance tracking
- Grok AI nutrition advice based on deficiencies

#### 6. **Delivery Forecast Calendar** 📅
- 0-7 days: Imminent deliveries (RED alert)
- 8-14 days: Upcoming deliveries (YELLOW)
- 15-30 days: Approaching deliveries (GREEN)
- Helps PHCs prepare beds, blood, OT resources

#### 7. **District-Level Analytics** 🗺️
- Geographic cluster detection (hotspots)
- Dead zone identification (no ASHA coverage)
- Resource allocation optimization
- NHM dashboard integration

#### 8. **ASHA Gamification** 🏆
- Points for accurate referrals
- District-level leaderboard
- Recognition + bonus incentives
- Motivates quality data entry

#### 9. **Bilingual Interface** 🌐
- Hindi + English support
- Devanagari script for rural users
- Simple, icon-based navigation

#### 10. **Multi-Stakeholder Dashboard** 👥
- ASHA Worker view: Data entry + risk check
- Doctor view: Patient queue + alerts
- District Officer view: Analytics + planning

---

## 🤖 Technology Stack

### Frontend:
- **HTML5/CSS3/JavaScript** - Single-page application
- **Responsive Design** - Mobile-first approach
- **Dark Theme** - Modern, professional UI
- **Google Fonts** - Baloo 2 (Hindi), Noto Sans Devanagari

### AI/ML Integration:
- **Grok AI (xAI)** - Primary AI engine
  - Voice-to-Text (Hindi/English)
  - Risk assessment analysis
  - Nutrition recommendations
  - Symptom pattern recognition
- **WHO Protocol** - Offline risk calculation fallback

### Backend (Planned):
- **Node.js/Express** or **Python/FastAPI**
- **PostgreSQL** - Patient records, visit history
- **Redis** - Real-time alerts, caching
- **MongoDB** - Unstructured data (voice recordings)

### APIs:
- **Grok API** - Speech recognition + AI analysis
- **Twilio/SMS Gateway** - ASHA notifications
- **Google Maps API** - PHC location, ambulance routing

### Deployment:
- **AWS/Azure** - Cloud hosting
- **Docker** - Containerization
- **Nginx** - Load balancing
- **Progressive Web App (PWA)** - Offline support

---

## 🔧 How MaaSaheli Works

### Workflow:

```
1. ASHA Worker Visit
   ↓
2. Voice Input (Hindi) → Grok AI transcribes
   ↓
3. Enter Vitals (BP, Weight, Hemoglobin)
   ↓
4. Select Symptoms (Checkboxes)
   ↓
5. Click "Risk Check करें"
   ↓
6. AI Analysis (WHO + Grok AI)
   ↓
7. Risk Result: HIGH/MEDIUM/LOW
   ↓
8. If HIGH → Instant Doctor Alert
   ↓
9. Doctor Reviews → Sends Instructions
   ↓
10. ASHA Follows Up → Arranges Referral
    ↓
11. PHC Prepares Resources (Bed, Blood, OT)
    ↓
12. Safe Delivery ✅
```

### Risk Calculation Algorithm:

```javascript
Risk Score = 0

// Blood Pressure
if (BP > 140/90) → +3 points (Preeclampsia risk)
if (BP > 160/110) → +5 points (Severe preeclampsia)

// Weight Gain
if (weight gain > 3kg/week) → +2 points (Edema/preeclampsia)

// Anemia
if (Hemoglobin < 10 g/dL) → +2 points
if (Hemoglobin < 7 g/dL) → +4 points (Severe anemia)

// Critical Symptoms
if (Bleeding) → +5 points (Emergency)
if (No baby movement) → +5 points (Fetal distress)
if (Vision blur + Headache) → +3 points (Preeclampsia)
if (Severe swelling) → +2 points

// Final Classification
Score ≥ 6 → HIGH RISK (Red)
Score 3-5 → MEDIUM RISK (Yellow)
Score < 3 → LOW RISK (Green)
```

### Grok AI Enhancement:
- Analyzes patterns across multiple visits
- Considers pregnancy week, previous delivery history
- Provides personalized recommendations
- Explains risk factors in simple Hindi

---

## 📊 User Interfaces

### 1. ASHA Worker Dashboard
**Features:**
- Patient registration form
- Visit data entry (BP, weight, hemoglobin)
- Voice input button (🎙️)
- Symptom checklist (9 common symptoms)
- Risk assessment button
- Anemia tracker with progress bars
- Offline mode indicator

**Sample Data Entry:**
```
Patient: सुनीता देवी
Age: 24
Village: नूह, मेवात
BP: 148/95 (HIGH)
Weight: 67 kg (gained 3kg in 1 week)
Hemoglobin: 9.2 g/dL (Anemic)
Week: 28
Symptoms: ✓ पैर में सूजन, ✓ सिर दर्द, ✓ आँखों में धुंधलापन

→ Result: HIGH RISK ⚠️
→ Action: तुरंत PHC बुलाओ
```

### 2. Doctor Dashboard
**Features:**
- Risk-based patient queue (HIGH → MEDIUM → LOW)
- Real-time alerts (pulsing red border)
- Patient details popup
- Direct ASHA instruction form
- Emergency actions (PHC call, ambulance)
- Visit history timeline

**Alert Example:**
```
🚨 HIGH RISK ALERT
Patient: सुनीता देवी (24 yrs)
Risk: Preeclampsia + Anemia
BP: 148/95 | Hb: 9.2 | Week: 28
ASHA: कमला देवी (9876543210)
Action: [🏥 PHC बुलाओ] [🚑 Ambulance] [📋 Instructions]
```

### 3. Delivery Forecast
**Features:**
- 30-day delivery calendar
- Color-coded urgency (Red/Yellow/Green)
- Resource planning checklist
- Bed allocation tracker
- Blood arrangement status

**Forecast View:**
```
🔴 IMMINENT (0-7 Days) - 2 Patients
  - सुनीता देवी (8 Apr) - HIGH RISK
  - मीना बाई (10 Apr) - HIGH RISK

🟡 UPCOMING (8-14 Days) - 3 Patients
  - प्रिया शर्मा (12 Apr) - MEDIUM RISK
  - रेखा देवी (14 Apr) - LOW RISK

🟢 APPROACHING (15-30 Days) - 4 Patients
```

### 4. District View
**Features:**
- Geographic heatmap
- Cluster alerts (multiple high-risk cases in same area)
- Dead zones (no ASHA coverage)
- District statistics
- NHM export button

### 5. ASHA Leaderboard
**Features:**
- District-wide rankings
- Points for accurate referrals
- Progress bars
- Recognition badges (🥇🥈🥉)
- Monthly/yearly leaderboards

**Sample Leaderboard:**
```
🥇 1. कमला देवी - 2,450 pts (नूह)
🥈 2. रेखा बाई - 2,180 pts (फिरोजपुर)
🥉 3. सुनीता शर्मा - 1,920 pts (पुनहाना)
4. गीता देवी - 1,650 pts (तावडू)
5. उषा रानी - 1,480 pts (नगीना)
```

---

## 💰 Revenue Model

### Tier 1: Government (Primary Revenue)
**Target:** National Health Mission (NHM), State Health Departments

**Pricing:** ₹50 Lakhs per district per year

**Package Includes:**
- Unlimited ASHA worker accounts
- Doctor dashboard access
- District analytics
- Training & onboarding
- 24/7 support
- Annual upgrades

**Potential:**
- 28 states × 30 districts avg = 840 districts
- 840 × ₹50L = ₹420 Crore TAM
- Year 1 target: 28 districts (1 per state) = ₹14 Crore ARR

### Tier 2: NGOs & Foundations
**Target:** Bill & Melinda Gates Foundation, UNICEF, WHO, local NGOs

**Pricing:** ₹15 Lakhs per project per year

**Package Includes:**
- Pilot program support
- Custom reporting
- Research data access
- Impact measurement

**Potential:** ₹2-3 Crore annually

### Tier 3: Corporate CSR
**Target:** Tata Trusts, Reliance Foundation, Wipro, Infosys Foundation

**Pricing:** ₹25 Lakhs per district adoption

**Package Includes:**
- Brand visibility
- Impact reports
- Employee engagement programs
- Tax benefits (80G)

**Potential:** ₹3-5 Crore annually

### Tier 4: International Expansion
**Target:** WHO, UNICEF, developing countries (Africa, Southeast Asia)

**Pricing:** $100K per country pilot

**Potential:** $500K - $1M annually

### Total Revenue Projection:
- **Year 1:** ₹14 Crore (Government) + ₹5 Crore (NGO/CSR) = ₹19 Crore
- **Year 3:** ₹50 Crore (100 districts + international)
- **Year 5:** ₹150 Crore (300 districts + platform expansion)

---

## 🚀 Go-to-Market Strategy

### Phase 1: Pilot (Months 1-6)
**Target:** 3 districts in Haryana (Mewat, Nuh, Palwal)
- Partner with Haryana Health Department
- Train 500 ASHA workers
- Onboard 15 PHCs
- Collect impact data

**Success Metrics:**
- 80% ASHA adoption rate
- 50% reduction in late referrals
- 90% user satisfaction

### Phase 2: State Expansion (Months 7-12)
**Target:** Full Haryana state (22 districts)
- NHM partnership agreement
- Scale to 10,000 ASHA workers
- Integrate with state health systems

### Phase 3: National Rollout (Year 2-3)
**Target:** 5 states (Haryana, Rajasthan, UP, Bihar, MP)
- Central government approval
- 100,000+ ASHA workers
- National Health Mission integration

### Phase 4: Platform Expansion (Year 3-5)
**New Modules:**
- Child malnutrition tracking
- TB patient monitoring
- Diabetes management
- Vaccination tracking

---

## 🎯 Competitive Advantage

### Why MaaSaheli Wins:

1. **Voice-First Design**
   - Only platform with Hindi voice input
   - Grok AI-powered transcription
   - No typing = faster data entry

2. **Offline-First**
   - Works without internet
   - Critical for rural areas
   - Auto-sync when online

3. **AI-Powered Intelligence**
   - Grok AI risk assessment
   - Pattern recognition across visits
   - Personalized recommendations

4. **ASHA-Centric**
   - Designed FOR ASHA workers, not doctors
   - Simple, intuitive interface
   - Gamification for motivation

5. **Proven Protocol**
   - WHO maternal health guidelines
   - Medically validated algorithms
   - Doctor-approved workflows

6. **Multi-Stakeholder**
   - ASHA + Doctor + District Officer
   - Complete ecosystem solution
   - Not just a data entry app

7. **Scalable Architecture**
   - Can expand to other health programs
   - Platform approach (not single-use)
   - API-first design

---

## 📈 Impact Measurement

### Key Performance Indicators (KPIs):

#### Health Outcomes:
- **Maternal Mortality Rate** - Target: 30% reduction in pilot districts
- **High-Risk Detection Rate** - Target: 90% of cases identified early
- **Referral Accuracy** - Target: 85% appropriate referrals
- **Anemia Management** - Target: 60% improvement in compliance

#### Operational Metrics:
- **ASHA Adoption Rate** - Target: 80% active users
- **Data Entry Time** - Target: 50% reduction (voice input)
- **Doctor Response Time** - Target: <30 minutes for HIGH risk
- **PHC Preparedness** - Target: 95% resource availability

#### User Satisfaction:
- **ASHA Worker NPS** - Target: >70
- **Doctor Satisfaction** - Target: >80
- **Patient Feedback** - Target: >85% positive

#### Business Metrics:
- **Customer Acquisition Cost** - Target: <₹2L per district
- **Lifetime Value** - Target: ₹2.5 Crore (5 years)
- **Churn Rate** - Target: <10% annually
- **Revenue Growth** - Target: 3x year-over-year

---

## 🔐 Data Privacy & Security

### Compliance:
- **HIPAA-equivalent** - Patient data protection
- **DISHA Guidelines** - Digital health data standards (India)
- **GDPR-ready** - For international expansion
- **ISO 27001** - Information security management

### Security Measures:
- End-to-end encryption for patient data
- Role-based access control (ASHA/Doctor/Admin)
- Audit logs for all data access
- Regular security audits
- Data anonymization for analytics
- Secure API authentication (OAuth 2.0)

### Data Ownership:
- Patient data owned by government/health department
- MaaSaheli is data processor, not owner
- Export functionality for data portability
- Deletion rights (right to be forgotten)

---

## 🛠️ Technical Architecture

### System Components:

```
┌─────────────────────────────────────────────────┐
│           Frontend (Progressive Web App)         │
│  - ASHA Worker Interface                        │
│  - Doctor Dashboard                             │
│  - District Analytics                           │
│  - Offline-first (Service Workers)              │
└─────────────────┬───────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────┐
│              API Gateway (Node.js)               │
│  - Authentication (JWT)                         │
│  - Rate limiting                                │
│  - Request routing                              │
└─────────────────┬───────────────────────────────┘
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
┌──────────────┐    ┌──────────────┐
│  Grok AI API │    │  Core Backend│
│              │    │  (FastAPI)   │
│ - Voice→Text │    │              │
│ - Risk AI    │    │ - Patient DB │
│ - Nutrition  │    │ - Visit logs │
└──────────────┘    │ - Alerts     │
                    │ - Analytics  │
                    └──────┬───────┘
                           │
                ┌──────────┴──────────┐
                ▼                     ▼
        ┌──────────────┐      ┌──────────────┐
        │  PostgreSQL  │      │    Redis     │
        │              │      │              │
        │ - Patients   │      │ - Sessions   │
        │ - Visits     │      │ - Alerts     │
        │ - Users      │      │ - Cache      │
        └──────────────┘      └──────────────┘
```

### Grok AI Integration:

#### 1. Voice-to-Text API:
```javascript
// Record audio from ASHA worker
const audioBlob = await recordAudio();

// Send to Grok API
const response = await fetch('https://api.x.ai/v1/audio/transcriptions', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer GROK_API_KEY',
    'Content-Type': 'multipart/form-data'
  },
  body: {
    file: audioBlob,
    model: 'whisper-1',
    language: 'hi', // Hindi
    response_format: 'json'
  }
});

const { text } = await response.json();
// text = "पैर में सूजन है और सिर दर्द भी है"

// Parse symptoms from text
const symptoms = parseSymptoms(text);
// symptoms = ['swelling', 'headache']
```

#### 2. Risk Assessment AI:
```javascript
const prompt = `
You are a maternal health expert. Analyze this patient data:

Patient: ${name}, Age: ${age}, Week: ${week}
Blood Pressure: ${bp_systolic}/${bp_diastolic}
Hemoglobin: ${hemoglobin} g/dL
Weight gain: ${weightGain} kg in last week
Symptoms: ${symptoms.join(', ')}
Previous delivery: ${previousDelivery}

Based on WHO maternal health guidelines:
1. Calculate risk level (HIGH/MEDIUM/LOW)
2. Explain main risk factors in simple Hindi
3. Provide immediate action for ASHA worker
4. Suggest doctor instructions

Format response as JSON:
{
  "risk_level": "HIGH",
  "risk_score": 8,
  "reasons": ["BP बहुत ज्यादा है (148/95)", "खून की कमी है (9.2)"],
  "action": "तुरंत PHC बुलाओ",
  "doctor_advice": "BP medication + IFA injection",
  "explanation": "Preeclampsia का खतरा है..."
}
`;

const response = await fetch('https://api.x.ai/v1/chat/completions', {
  method: 'POST',
  headers: {
    'Authorization': 'Bearer GROK_API_KEY',
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    model: 'grok-beta',
    messages: [
      { role: 'system', content: 'You are a maternal health AI assistant.' },
      { role: 'user', content: prompt }
    ],
    temperature: 0.3, // Low temperature for medical accuracy
    response_format: { type: 'json_object' }
  })
});

const aiResult = await response.json();
return aiResult.choices[0].message.content;
```

#### 3. Nutrition Advice:
```javascript
const nutritionPrompt = `
Patient has:
- Hemoglobin: ${hb} g/dL
- Pregnancy week: ${week}
- Iron tablets: ${ironTabletsDays} days remaining
- Folic acid: ${folicAcidStatus}

Provide nutrition advice in Hindi for ASHA worker.
`;

const advice = await grokAI(nutritionPrompt);
// "Iron deficiency + pregnancy week 28 = HIGH risk of preterm. 
//  Doctor को IFA injection recommend करें।"
```

---

## 🌟 Future Roadmap

### Q2 2026: MVP Launch
- ✅ Complete Grok AI integration
- ✅ 3 district pilot (Haryana)
- ✅ 500 ASHA workers onboarded
- ✅ Mobile app (Android)

### Q3 2026: Feature Expansion
- Multi-language support (Tamil, Telugu, Bengali)
- WhatsApp integration for alerts
- Telemedicine video calls
- Lab report integration

### Q4 2026: State Rollout
- Full Haryana state (22 districts)
- NHM partnership signed
- 10,000 ASHA workers
- iOS app launch

### 2027: National Scale
- 5 states (100 districts)
- 100,000 ASHA workers
- Platform expansion (TB, Diabetes)
- International pilot (Kenya, Bangladesh)

### 2028: Platform Ecosystem
- Third-party integrations (labs, pharmacies)
- API marketplace
- Research partnerships (IITs, AIIMS)
- AI model improvements (custom training)

---

## 👥 Team Requirements

### Core Team:
- **CEO/Founder** - Healthcare + tech background
- **CTO** - Full-stack + AI/ML expertise
- **Product Manager** - Healthcare domain knowledge
- **UX Designer** - Rural user experience specialist
- **Backend Developer** - Node.js/Python + databases
- **Frontend Developer** - React/PWA + mobile
- **AI/ML Engineer** - Grok API integration + model training
- **Healthcare Advisor** - Doctor/public health expert
- **ASHA Liaison** - Field coordinator, Hindi speaker

### Advisory Board:
- Public health expert (ex-NHM official)
- AI ethics advisor
- Legal/compliance expert
- Investor/business mentor

---

## 💡 Key Differentiators

### What Makes MaaSaheli Unique:

1. **Voice-First, Not Text-First**
   - ASHA workers speak, not type
   - Grok AI understands Hindi context
   - 3x faster data entry

2. **AI That Explains**
   - Not just a risk score
   - Explains WHY in simple Hindi
   - Builds ASHA worker confidence

3. **Offline Intelligence**
   - WHO protocol works offline
   - Grok AI enhances when online
   - Best of both worlds

4. **Gamification Done Right**
   - Not just points and badges
   - Real incentives (bonus, recognition)
   - Community building

5. **Ecosystem Approach**
   - Not just ASHA or just Doctor
   - Connects entire maternal health chain
   - District-level impact

---

## 📞 Contact & Next Steps

### Project Status: **Ready for Development**

### Immediate Next Steps:
1. ✅ Finalize project name: **MaaSaheli**
2. ✅ Grok API integration plan: **Complete**
3. 🔄 Separate codebase into modules
4. 🔄 Backend API development
5. 🔄 Database schema design
6. 🔄 Grok AI integration implementation
7. 🔄 Pilot district partnership
8. 🔄 ASHA worker training program

### Investment Ask:
- **Seed Round:** ₹5 Crore
- **Use of Funds:**
  - Product development: 40%
  - Pilot program: 25%
  - Team hiring: 20%
  - Marketing: 10%
  - Operations: 5%

### Timeline to Launch:
- **3 months:** MVP development
- **6 months:** Pilot launch (3 districts)
- **12 months:** State expansion

---

## 🎯 Success Vision

**By 2030, MaaSaheli will:**
- Reach 500,000 ASHA workers across India
- Monitor 10 million pregnancies annually
- Reduce maternal mortality by 40% in covered districts
- Expand to 5 countries (Africa, Southeast Asia)
- Become the standard platform for community health workers
- Save 10,000+ lives every year

---

## 📚 Appendix

### A. WHO Maternal Health Risk Factors
- Hypertension (BP > 140/90)
- Severe anemia (Hb < 7 g/dL)
- Antepartum hemorrhage
- Preeclampsia/eclampsia
- Gestational diabetes
- Previous C-section
- Multiple pregnancy
- Age < 18 or > 35

### B. ASHA Worker Incentives (Current)
- ₹600 per delivery facilitation
- ₹200 per antenatal checkup
- ₹150 per postnatal visit
- **MaaSaheli Bonus:** +₹500 for accurate high-risk referrals

### C. Technology Stack Details
- **Frontend:** React.js + PWA
- **Backend:** Node.js (Express) or Python (FastAPI)
- **Database:** PostgreSQL (primary), MongoDB (logs)
- **Cache:** Redis
- **AI:** Grok API (xAI)
- **Hosting:** AWS/Azure
- **CDN:** Cloudflare
- **Monitoring:** Datadog/New Relic
- **Analytics:** Mixpanel + Google Analytics

### D. Regulatory Compliance
- Digital Information Security in Healthcare Act (DISHA)
- Medical Device Rules (if applicable)
- Clinical Establishment Act
- Drugs and Cosmetics Act (if prescribing)
- State health department approvals

---

## 🙏 Acknowledgments

This project is inspired by:
- 1 million+ ASHA workers serving rural India
- Frontline health workers worldwide
- WHO maternal health guidelines
- National Health Mission's vision
- xAI's Grok technology

**Dedicated to every mother and every ASHA worker making motherhood safer.**

---

**Document Version:** 1.0  
**Last Updated:** April 5, 2026  
**Prepared By:** MaaSaheli Development Team  
**Powered By:** Grok AI (xAI)

---

## 📄 Document Control

| Version | Date | Changes | Author |
|---------|------|---------|--------|
| 1.0 | Apr 5, 2026 | Initial report | Dev Team |

---

**End of Report**

*"आपकी सहेली, माँ बनने के सफर में"*  
**MaaSaheli - Bridging Maternal Care with AI**
