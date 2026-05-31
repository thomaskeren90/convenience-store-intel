# FRANCHISE SYSTEM — Complete Blueprint

---

## PART 1: THE BLUEPRINT

### What You Own

```
YOUR COMPANY:
├── Brand name + logo (trademark)
├── POS software (your IP)
├── Central inventory engine
├── Supplier/Vendor agreements
├── Franchise contracts
├── Training IP + SOP manuals
├── Real estate leads (not assets)
└── Payment settlement system

YOUR FRANCHISEES OWN:
├── Store lease
├── Store build-out
├── Inventory capital
├── Staff hiring
├── Daily operations
└── Local relationships
```

### How Money Flows

```
      FRANCHISEE                           YOUR COMPANY
  ┌──────────────────┐                ┌──────────────────┐
  │ Customer pays    │                │                   │
  │ Rp 100,000       │                │                   │
  └────────┬─────────┘                └──────────────────┘
           │                                        ▲
           ▼                                        │
  ┌──────────────────┐                             │
  │ POS records sale │                             │
  │ Revenue: 100K    │     6% royalty = Rp 6,000───┘
  └────────┬─────────┘                              
           │                                        
           ▼                                        
  ┌──────────────────┐                              
  │ COGS (68%): 68K  │──── pays suppliers──────────►
  └────────┬─────────┘                              
           │                                        
           ▼                                        
  ┌──────────────────┐                              
  │ Franchisee keeps  │                             
  │ margin: 26K      │                              
  └──────────────────┘                              
```

### Your Revenue Model

| Revenue Stream | Per Store/Month | 100 Stores | 1,000 Stores |
|---------------|-----------------|-----------|-------------|
| Royalty (6%) | Rp 9-15 juta | Rp 900-1,500 juta | Rp 9-15 Miliar |
| Franchise fee (amortized) | Rp 5 juta | Rp 500 juta | Rp 5 Miliar |
| Supplier rebate (3%) | Rp 4-6 juta | Rp 400-600 juta | Rp 4-6 Miliar |
| Private label margin | Rp 2-5 juta | Rp 200-500 juta | Rp 2-5 Miliar |
| **Total** | **Rp 20-31 juta** | **Rp 2-3.1 Miliar** | **Rp 20-31 Miliar** |

### Your Costs

| Cost | Per Month | At 100 Stores |
|------|-----------|---------------|
| Tech team (developers, ops) | Rp 200-400 juta | Same |
| Data center / cloud | Rp 20-50 juta | Same |
| Support team (10 people) | Rp 50-100 juta | Rp 50-100 juta |
| Marketing | Rp 50-100 juta | Rp 50-100 juta |
| Management | Rp 50-100 juta | Rp 50-100 juta |
| **Total cost** | **Rp 370-750 juta** | **Rp 370-750 juta** |

**Break-even: ~50-80 stores**

### The Atrans Parallel

```
ATRANS:
├── Doesn't own cars
├── Collects money from drivers
├── Promises payment to owner
├── Finds drivers
├── Software manages everything

YOUR FRANCHISE:
├── Doesn't own stores
├── Collects royalty from franchisees
├── Promises supply chain to stores
├── Finds franchisees
├── Software manages everything
```

---

## PART 2: TECHNOLOGY STACK RESEARCH

### Global Convenience Store Tech Stacks

#### 7-Eleven Japan
| Layer | System | Notes |
|-------|--------|-------|
| **POS** | NEC TWINPOS G9 + Custom 7-Eleven software | Runs on Windows Embedded. Toughest POS in the industry |
| **Back-office** | SAP ERP (finance, HR, procurement) | Standardized for 21,000+ stores |
| **Inventory** | Custom "7-Eleven Total System" | Developed in-house since 1970s. 40+ years of refinement |
| **Supply Chain** | Custom "Chain Store System" | Allocates inventory based on weather, events, day-of-week |
| **Store Systems** | NEC server in each store | Connects POS, back-office, ordering terminal |
| **Ordering** | Handheld scanner (NEC) | Store staff scan shelves, system suggests order quantities |
| **Analytics** | In-house + NEC | AI-based demand forecasting since 2010 |
| **Payment** | Custom + 7pay (mobile app) | Own payment gateway, own charge card |
| **Loyalty** | 7Club + nanaco (own e-money) | One of Japan's largest e-money systems |
| **Infrastructure** | Private MPLS network | All 21,000 stores connected on dedicated network |

**Their IT team:** 800+ engineers (yes, eight hundred)

#### Lawson Japan
| Layer | System | Notes |
|-------|--------|-------|
| **POS** | Custom "Lawson POS System" | Built on Windows, connects to central cloud |
| **Kiosk** | "Loppi" Multimedia terminal | In-store machine for tickets, bills, copies — generates massive traffic |
| **Back-office** | SAP + Oracle | Hybrid approach |
| **Inventory** | Custom "Demand Chain Management" | AI-powered, adjusts orders per store per hour |
| **Ordering** | Tablet-based (Android) | Staff use tablets, not scanners |
| **Analytics** | Google Cloud + In-house AI | Predicts what to stock by hour, weather, events |
| **Payment** | Rakuten Pay + PayPay + Nanaco | Multiple integrations |
| **Loyalty** | Ponta card (Own system) | 100M+ users, shared with other retailers |
| **Infrastructure** | Cloud hybrid (GCP + own DC) | Migrating gradually to cloud |

**Their IT team:** ~500 engineers

#### FamilyMart Japan/Indonesia
| Layer | System | Notes |
|-------|--------|-------|
| **POS** | Fujitsu POS + Custom "Famima System" | Standard Japanese POS |
| **Back-office** | SAP | Global standard |
| **Inventory** | Custom + Fujitsu | Order by smartphone |
| **Kiosk** | Famima.com | Online ordering + in-store pickup |
| **Payment** | FamiPay + QRIS (Indonesia) | Japan: own wallet. Indo: QRIS standard |
| **Loyalty** | Famima Card (Japan) | Not yet in Indonesia |
| **Infrastructure** | Cloud (AWS Japan) + On-prem | |

**Their IT team:** ~300 engineers

#### Circle K (Global — Couche-Tard)
| Layer | System | Notes |
|-------|--------|-------|
| **POS** | Radiant Systems (now NCR) | Standard NCR retail POS |
| **Back-office** | PDI Technologies (Professional Datasolutions) | Industry standard for c-stores in North America |
| **Inventory** | Blue Yonder (JDA) | Forecasting + replenishment |
| **Supply Chain** | Manhattan Associates | WMS + TMS |
| **Payment** | PDI Payments | Integrated payment processing |
| **Loyalty** | "Circle K Easy Pay" + Fuel Rewards | App-based |
| **Infrastructure** | Cloud (Azure) + On-prem | |

**Their IT team:** ~400 engineers

#### Indomaret Indonesia
| Layer | System | Notes |
|-------|--------|-------|
| **POS** | **Custom In-House** | Built by Salim Group IT division. Tablet-based newer version rolling out |
| **Back-office** | **SAP** (Salim Group standard) | Finance, HR, procurement |
| **Inventory** | **Custom In-House** | Real-time from all 22,000 stores |
| **Warehouse** | **Custom WMS** | 40+ DCs running their own system |
| **Ordering** | Mobile app (Android) | Franchisee/staff orders via app |
| **Payment** | Indomaret Card + QRIS + all banks | Own prepaid card |
| **Loyalty** | "Indomaret Club" | Points-based |
| **Infrastructure** | Cloud + On-prem hybrid | Move underway to cloud |
| **Franchise Portal** | **Custom Web App** | Franchisee dashboard |

**Their IT team:** ~100-150 engineers (shared across Salim Group)

#### Alfamart Indonesia
| Layer | System | Notes |
|-------|--------|-------|
| **POS** | **Custom In-House** | Built by PT Sumber Alfaria Teknologi (their tech subsidiary) |
| **Back-office** | **Oracle JD Edwards** | Finance, HR, procurement |
| **Inventory** | **Custom** + Blue Yonder integration for forecasting | |
| **Warehouse** | **Custom WMS** | 30+ DCs |
| **Ordering** | Mobile app (Android) | |
| **Payment** | Alfamart Card + QRIS + all banks | Own prepaid "Alfamart Card" |
| **Loyalty** | "ALFA Rewards" | Points-based, app-integrated |
| **Franchise Portal** | **Custom Web App** | |
| **Infrastructure** | Cloud (AWS) + On-prem | More cloud than Indomaret |

**Their IT team:** ~100 engineers (dedicated tech subsidiary)

### Summary Comparison

| Feature | 7-Eleven | Lawson | FamilyMart | Indomaret | Alfamart |
|---------|---------|--------|-----------|-----------|---------|
| POS Custom? | ✅ NEC-based | ✅ Custom | ✅ Fujitsu-based | ✅ Custom | ✅ Custom |
| Backend | SAP | SAP + Oracle | SAP | SAP | Oracle JDE |
| Inventory | Custom 40yr | Custom AI | Custom | Custom | Custom + BY |
| Warehouse | Custom | Custom | Custom | Custom | Custom |
| Cloud | Private MPLS | GCP | AWS | Hybrid | AWS |
| IT team size | 800+ | 500+ | 300+ | 150+ | 100+ |
| Mobile app ordering | ✅ Handheld | ✅ Tablet | ✅ Smartphone | ✅ Smartphone | ✅ Smartphone |

### Your Tech Stack (Build, Not Buy)

Given Indonesia context, copy **Indomaret/Alfamart model** — custom POS, custom inventory, Odoo for back-office.

```
FRONTEND:
├── POS App (tablet/web): React.js or Flutter — runs on Rp 2 juta tablet
├── Franchisee Portal: Next.js web app — accessible from any phone
├── Customer App: Flutter — eventually for loyalty + ordering
├── Admin Dashboard: React.js — real-time view of all stores
└── Warehouser App: React Native or Flutter — for pickers

BACKEND:
├── API Layer: Node.js / Cloudflare Workers (we already have this)
├── Database: PostgreSQL (scales to thousands of stores)
├── Cache: Redis (for real-time inventory)
├── File Storage: MinIO or S3-compatible
├── Offline Support: PouchDB / SQLite on POS device
└── Back-office: Odoo (accounting, HR, procurement)

INFRASTRUCTURE:
├── Cloud: AWS Jakarta Region (or local: IDCloudHost)
├── Container: Docker + Kubernetes (scale as stores grow)
├── Monitoring: Grafana + Prometheus
├── CI/CD: GitHub Actions
└── Cost target: Rp 50-100 juta/month at 1,000 stores
```

**Total build cost:** Rp 500 juta-1 Miliar
**Build time:** 6-9 months for MVP with 2-3 developers
**Monthly cloud cost:** Rp 2-5 juta at 10 stores → Rp 50-100 juta at 1,000 stores

---

## PART 3: STORE SOP — TRAINING MANUAL

### Chapter 1: Store Opening (05:30 - 06:00)

```
1. ARRIVE — 15 minutes before opening
   □ Clock in on POS
   □ Change into uniform (inside store)
   □ Wash hands

2. PREPARE CASH
   □ Count starting cash from safe (Rp 1,500,000 standard)
   □ Log count in POS → system verifies
   □ Arrange cash in drawer: Rp 50K, Rp 20K, Rp 10K, Rp 5K, Rp 2K, coins
   □ If count wrong → call supervisor, don't touch anything

3. TURN ON SYSTEMS
   □ Main POS tablet/register — press "Open Store"
   □ Back-office computer
   □ Chiller / freezer — check temperature (must be 2-8°C / -18°C)
   □ Lights — all on
   □ AC — set to 24°C
   □ Sound system — low volume

4. RESTOCK SHELVES
   □ Check yesterday's restock list (printed by system)
   □ Front-facing: pull items forward (facing)
   □ Expired items: check dates, remove, log in system
   □ Damaged items: remove, log in system

5. CLEAN
   □ Sweep entire store
   □ Mop wet areas (near chiller, entrance)
   □ Wipe shelves (visible dust)
   □ Clean toilet (if applicable)
   □ Empty trash bin
```

### Chapter 2: Customer Service (Every Transaction)

```
GREETING PROTOCOL — Must say all three:
   1. "Selamat Pagi/Siang/Sore" (depending on time)
   2. "Ada yang bisa dibantu?" (offer help)
   3. "Silakan" (after completing)

SCANNING PROTOCOL:
   □ Scan barcode on center of label
   □ If barcode won't scan → type product code manually
   □ If code not found → put aside, log in "Unscanned Items" form in POS

PAYMENT PROTOCOL:
   Cash:
     □ Say amount due: "Total Rp [amount], ya Kak"
     □ Count money received aloud
     □ Put money in drawer BEFORE giving change
     □ Count change aloud: "Kembaliannya Rp [amount], Kak"
     □ Give receipt + items + change together

   QRIS:
     □ Show QR on POS screen
     □ Wait for customer to scan and confirm
     □ Say "Pembayaran berhasil" when POS confirms

   Card / E-Money:
     □ Tap card on EDC machine
     □ Wait for "Approved" — show customer the screen
     □ Print receipt if requested

CLOSING PROTOCOL:
   □ "Terima kasih, Kak. Silakan datang kembali."
   □ Eye contact + smile
```

### Chapter 3: Stock Management (Hourly)

```
LOW STOCK ALERT — System notifies you when:
   □ Quantity falls below minimum threshold
   □ High-volume item hasn't sold today (possible theft)
   □ Temperature out of range (chiller/freezer)

WHEN RESTOCKING:
   □ New items behind older items (FIFO: First In, First Out)
   □ Check expiration when placing (nearest expiry goes in front)
   □ Don't block fire extinguisher or emergency exit
   □ Keep aisle clear — don't leave boxes in walkway

DAILY ORDER (16:00 automatic, can adjust 14:00-15:00):
   □ System suggests order based on:
        - Yesterday's sales
        - Same day last week
        - Upcoming holidays
        - Current inventory
   □ Store staff can adjust quantities up/down
   □ Confirm by 15:00 → delivery next morning
```

### Chapter 4: Cash Management (End of Shift)

```
END OF SHIFT PROCEDURE:
   □ Count cash in drawer (by denomination)
   □ Log count in POS
   □ System calculates expected cash:
        Starting cash + Sales - Change given - Expenses = Expected
   □ If variance > Rp 10,000 → investigate each transaction
   □ Seal cash in deposit bag with shift report
   □ Supervisor verifies within 1 hour

NIGHTLY DEPOSIT:
   □ Cash > Rp 5 juta → armored car pickup (scheduled)
   □ Cash < Rp 5 juta → store safe, deposit next morning
   □ Never walk to bank with more than Rp 5 juta
```

### Chapter 5: Store Closing (22:30 - 23:00)

```
1. CLOSING PROCESS (30 min before close)
   □ Turn off signboard light
   □ Lower music volume
   □ Stop restocking
   □ Count cigarettes (highest theft item)

2. CASH SETTLEMENT
   □ Count all cash
   □ Log final count in POS
   □ Prepare deposit bag
   □ Leave only Rp 500,000 in drawer for next shift

3. STORE SHUTDOWN
   □ Check chiller/freezer temperatures — log in system
   □ Turn off non-essential lights (keep security lights on)
   □ Lock all doors
   □ Activate alarm
   □ Set CCTV to record overnight

4. DEPARTURE
   □ Sign out
   □ Take deposit bag (if no armored car)
   □ Lock gate
   □ Confirm CCTV live feed on phone
```

### Chapter 6: Theft Prevention

```
THEFT INDICATORS (STOP THESE):
   □ Customer wearing oversized clothing/jacket on hot day
   □ Customer lingering without buying
   □ Customer paying with large bill for small item (common scam)
   □ Multiple customers entering together (distraction team)
   □ Customer asking many questions while friend near cigarettes

EMPLOYEE THEFT PREVENTION:
   □ System tracks every voided transaction (manager must approve voids)
   □ System tracks every "no sale" / drawer open
   □ Surprise cash count weekly
   □ CCTV covers: register, cigarettes, alcohol, entrance
   □ Never leave register unattended — even to bathroom
   □ If register is left open → close drawer and take key
```

---

## PART 4: WAREHOUSE & DISTRIBUTION DESIGN

### Distribution Center Layout (Standard: 3,000-5,000 m²)

```
┌────────────────────────────────────────────────────────┐
│                   RECEIVING DOCK                        │
│   (6-8 truck bays, 45° parking, levelators)            │
└────────────────────────┬───────────────────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────────────────┐
│                   INBOUND / QC                          │
│   • Scan all incoming goods                            │
│   • Check quantity vs PO                               │
│   • Check expiration (min 70% shelf life remaining)    │
│   • Reject damaged goods (take photo, log in system)   │
│   • Print pallet labels (SSCC barcode)                 │
└────────────────────────┬───────────────────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────────────────┐
│                    WAREHOUSE FLOOR                      │
├─────────────────┬─────────────────┬────────────────────┤
│                 │                 │                    │
│  DRY AMBIENT   │   CHILLED       │   FROZEN           │
│  20-28°C       │   2-8°C         │   -18 to -25°C    │
│  Makanan       │  Susu, yogurt   │  Es krim, frozen   │
│  Minuman       │  Sosis, bakso   │  food              │
│  Household     │  Fresh fruit    │                    │
│  Cigarettes    │                 │                    │
│                │                 │                    │
│  2,000 m²      │   400 m²        │   200 m²           │
└────────────────┴─────────────────┴────────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────────────────┐
│                   PICKING AREA                          │
│   • System generates pick list per store                │
│   • Picker follows route optimized path                 │
│   • Voice pick or pick-by-light system                  │
│   • Pack in tote/bin per store                          │
│   • Each store = 2-8 totes (ambient + chilled + frozen) │
└────────────────────────┬───────────────────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────────────────┐
│                   DISPATCH / STAGING                    │
│   • Staging lanes (one per delivery route)              │
│   • Load totes in reverse delivery order                │
│     (first store visited = last loaded)                 │
│   • Scan all totes before loading                       │
│   • Print delivery manifest per truck                   │
└────────────────────────┬───────────────────────────────┘
                         │
                         ▼
┌────────────────────────────────────────────────────────┐
│                   SHIPPING DOCK                         │
│   • 4-6 truck bays                                     │
│   • Roller conveyor for easy loading                    │
│   • Departure time: 04:00 AM sharp                      │
└────────────────────────────────────────────────────────┘
```

### Store Delivery Schedule

| Type | Frequency | Delivery Time | Order Cut-off |
|------|-----------|---------------|---------------|
| Dry goods (snacks, drinks, household) | Every 2 days | 05:00-07:00 | 15:00 day before |
| Chilled (milk, yogurt, juice) | Daily | 05:00-06:00 | 15:00 day before |
| Frozen (ice cream, frozen food) | Every 2 days | 05:00-06:00 | 15:00 day before |
| Bread / fresh food | Daily | 05:00-05:30 | 14:00 day before |
| Cigarettes | Weekly (or direct from distributor) | Any | N/A |

### DC Staffing

| Role | Per Shift | Per Day (2 shifts) |
|------|-----------|-------------------|
| Receiving clerk | 2 | 4 |
| Inventory control | 1 | 2 |
| Pickers (ambient) | 8 | 16 |
| Pickers (chilled) | 3 | 6 |
| Loaders | 4 | 8 |
| Supervisor | 1 | 2 |
| Admin | 2 | 2 |
| **Total** | **21** | **40** |

### DC Serving Radius

| Efficiency | Stores Per DC | Radius | Trucks Needed |
|-----------|--------------|--------|---------------|
| Optimized | 300-500 stores | 50-80 km | 15-25 trucks |
| Practical | 150-250 stores | 30-50 km | 10-15 trucks |

### Technology in the DC

| System | Purpose | Cost (Rp) |
|--------|---------|-----------|
| WMS (Odoo WMS or custom) | Receive, put away, pick, ship | 200-400 juta |
| Voice picking system | Hands-free picking (wearable) | 100-200 juta |
| Barcode scanners (Zebra) | All receiving/shipping | 50-100 juta |
| Label printers (Zebra) | Pallet/store labels | 20-30 juta |
| Handheld terminals | Inventory count | 30-50 juta |
| Conveyor belt | Move totes to staging | 100-300 juta |
| Racking (pallet + cantilever) | Storage | 300-500 juta |
| Forklifts (electric) x3 | Pallet handling | 600-900 juta (used) |
| Cold room panels | Chiller + freezer rooms | 200-500 juta |
| **Total DC setup** | | **~Rp 1.6-3 Miliar** |

### Your Distribution Model (Start Small)

```
PHASE 1: Direct Store Delivery (0-30 stores)
   ┌─────────────┐
   │ Your DC     │───► Store 1
   │ (rent small  │───► Store 2
   │   garage)    │───► Store 3
   └─────────────┘    etc.

PHASE 2: Hub & Spoke (30-150 stores)
   ┌─────────────┐     ┌──────────┐
   │ Main DC     │───► │ Hub A    │───► Stores 1-50
   │             │───► │ Hub B    │───► Stores 51-100
   └─────────────┘     └──────────┘

PHASE 3: Multi-DC (150+ stores)
   ┌─────────────┐
   │ DC Jakarta  │───► Stores in Jabodetabek
   │ DC Bandung  │───► Stores in West Java
   │ DC Surabaya │───► Stores in East Java
   └─────────────┘
```

---

## NEXT STEPS

1. Read Part 2 tech stack → decide what to build vs buy
2. Adapt Part 3 SOP → translate to Bahasa Indonesia, simplify for your brand
3. Use Part 4 warehouse plan → find first warehouse location (start with 200 m² garage)
4. Build the system → then sell the franchise

Ready to start building the actual POS software? I can write the first version — tablet-based, offline-capable, connects to Cloudflare Worker. That's your MVP.
