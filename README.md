<h1 align="center">Hi, I'm Ihor Hrymut 👋</h1>
<h3 align="center">Server Engineer & Mobile App Developer · Uzhhorod, Ukraine 🇺🇦</h3>

<p align="center">
  <a href="mailto:Ihor.hrymut@gmail.com"><img src="https://img.shields.io/badge/Email-Ihor.hrymut%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

I build tools that sit where **infrastructure meets the end user**. On the server side I work with monitoring and keeping systems healthy; on the mobile side I turn that data into fast, clear apps that let engineers react from anywhere.

### 🧰 Tech stack

| Area | Technologies |
|------|--------------|
| **Mobile** | ![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white) |
| **Architecture** | BLoC pattern (flutter_bloc), Provider, repository layer, typed models with json_serializable |
| **Monitoring** | ![Zabbix](https://img.shields.io/badge/Zabbix-CC0000?logo=zabbix&logoColor=white) Zabbix JSON-RPC API: hosts, triggers, events, items, history, graphs, scripts |
| **Integration** | REST / JSON-RPC over HTTP, authentication & session handling |
| **Product** | Localization (EN · UK · RU · DE), persistent settings, Material UI |

---

## ⭐ Featured project: Zabbix Mobile Client

> **Your whole monitoring infrastructure in your pocket.**
> A native-feeling Flutter app that connects directly to the Zabbix API and gives on-call engineers everything they need without opening a laptop.

*Source code is private (commercial project). Demo and details available on request.*

**What it does**

- 🚨 **Live problem feed** with severity filtering and configurable auto-refresh, so new incidents appear without touching the screen
- ✅ **Acknowledge problems** with a comment straight from the phone, and view the full event history of each trigger
- 📊 **System status** dashboard and a list of **resolved problems**
- 🔎 **Overview** by host group → host → latest values, with item **history** and graphs
- 📈 **Graphs** per host group and host, full-screen with pinch-to-zoom
- ⚙️ **Run Zabbix scripts** on hosts remotely and see the output
- 🖥️ **Multiple Zabbix servers** in one app, saved on the device
- 🌍 **4 languages**: English, Ukrainian, Russian, German
- 🔆 Screen stays awake while monitoring, handy for a wall or desk display

**How it's built**

- **Flutter / Dart**, recently migrated to the latest Flutter SDK and libraries
- **BLoC architecture** separating UI, business logic and the API layer
- **Typed request/response models** generated with `json_serializable` for 12+ Zabbix API methods
- Clean repository layer over the Zabbix **JSON-RPC** API (`user.login`, `trigger.get`, `event.get`, `event.acknowledge`, `host.get`, `hostgroup.get`, `item.get`, `history.get`, `graph.get`, `script.get`, `script.execute`, …)
- Android today, **iOS version in progress**

---

### 💼 Open to

- Mobile app development (Flutter, Android / iOS)
- Monitoring dashboards and integrations for Zabbix and other server tools
- Server infrastructure and monitoring setup

📫 **Get in touch:** [Ihor.hrymut@gmail.com](mailto:Ihor.hrymut@gmail.com)

<sub>Zabbix is a registered trademark of Zabbix LLC. This project is an independent client and is not affiliated with Zabbix LLC.</sub>
