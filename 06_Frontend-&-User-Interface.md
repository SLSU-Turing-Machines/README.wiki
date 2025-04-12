# Overview
**Buoy** is a Flutter-based mobile application focused on protecting users from phishing attacks. Its frontend is crafted for speed, clarity, and security, offering users a smooth and responsive experience on both Android and iOS devices.

- **Framework**: Built using **Flutter**, which allows for a single codebase across platforms with native performance and beautiful UI rendering through the widget system.
- **Design Language**: Uses Flutter's material design components to ensure visual consistency, intuitive navigation, and adherence to mobile UI best practices.
- **Core Screens & Navigation**:
  - **Home**: Acts as a dashboard that greets the user with essential info and quick access to key features.
  - **Detect**: Central functionality—users input a URL, and the app uses AI to scan for phishing threats. Includes a prominent "Check to Bait" button and clear result feedback.
  - **Reports**: Displays a list of flagged URLs, fostering a community-aware approach to online threats.
  - **Profile**: Shows user information and reported phishing links.
  - **Settings**: Allows users to change preferences, notification settings, security options, and personal data.

### UI/UX Goals:

- **Intuitive Interaction**: Designed to minimize learning curve—even first-time users can start detecting threats quickly.
- **Cross-Platform Consistency**: Flutter ensures consistent behavior and look across devices with built-in widgets and platform-adaptive design.
- **Security & Trust**: Clean layouts, concise messages, and immediate feedback establish user trust—critical in a security-focused app.

***

# UI Design Guidelines
## Color palette 
Buoy’s color palette is designed to balance trust, alertness, and usability, aligning with the app's core mission of promoting online safety through phishing detection. The palette emphasizes clarity and emotional cues to help users quickly interpret the app’s feedback.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![Light Mode (1)](https://github.com/user-attachments/assets/404c3c62-ed48-473b-ab71-42782c93fd50)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;![Dark Mode (1)](https://github.com/user-attachments/assets/660ec711-8ade-44ba-b547-5021a1b51730)

## Typography
The Buoy app uses the Gotham font family across all screens. We applied different font weights—Regular, Medium, and Bold—to create clear visual hierarchy and maintain a clean, modern interface.

##  Dark/Light Mode Considerations
- **Dark Mode** is supported for user comfort and accessibility, especially in low-light environments.
- Theme adjusts background colors, text contrast, and button styles dynamically using Flutter's ThemeMode.system.
- All text maintains high contrast (e.g., white on dark backgrounds and dark gray on light backgrounds).
- Color-coded alerts (e.g., red for phishing) retain their meaning and visibility in both modes.


## **Navigation System**

### **Routing & Navigation Logic**

- Buoy uses a **custom bottom navigation bar** instead of relying on Flutter’s default BottomNavigationBar. This allows for full control over styling, icons, labels, and behavior.
- Navigation is **state-driven**, managed through a central **App State** that determines which page to display based on user actions.
- When a user taps a nav icon, the App State updates accordingly, and the new screen is rendered within the main layout.
- This approach avoids stacking routes unnecessarily and provides a smoother UX, especially for mobile.

---

### **Page Layout Breakdown**

- **Custom Bottom Navigation Bar**:
  - Persistent across all main screens (Home, Detect, Reports, Profile, Settings).
  - Includes icons and labels, with visual indication of the active tab.
  - Handles onTap events to update App State.

- **Header (Optional per Page)**:
  - Some screens use a simple header with a title or back button.
  - Not part of a global layout—added where needed.

- **Body**:
  - Controlled by App State.
  - Displays the corresponding screen widget based on the selected nav item.

- **No traditional footer or sidebar** is used, as Buoy is designed specifically for a mobile environment.

---

### **Page Transitions & Guards**

- **Page transitions** are **instant** with minimal animation to keep the app fast and responsive.
- No Navigator stacks are used for main tabs, so navigation feels fluid and native.
- **Route guards** are implemented through **App State checks**:
  - If a user isn't signed in, they are limited to anonymous features.
  - Certain screens (e.g., Profile, Reports) show limited or no content if accessed without authentication.

## **Accessibility**

### **Screen Readers**
* Semantic labels for icons (e.g., "Detect tab, button").
* Dynamic descriptions for scan results ("Warning: phishing risk detected").


## FlutterFlow-Specific Notes

### **Theme Sync**

* Colors and fonts are defined in FlutterFlow’s Theme Manager.
* Override auto-generated code with custom theme.dart if needed.

### **Component Library**
* Reusable custom widgets (e.g., PhishingResultCard) reduce duplication.


***
# **UI/UX Design Summary: Form Meets Function**  

Buoy’s interface mirrors its **core purpose as a phishing shield** through intentional design choices that balance **urgency, trust, and ease of use**.  

### **1. Visual Identity = Security First**  
- **Alert-Driven Color Palette**  
  - Dominant reds (`#D91A1A`) mimic real-world "danger" signals (e.g., stop signs, warnings).  
  - Cool blues (`#4899EA`) counterbalance with calm reliability for safe states.  

- **Custom Loading Animation**  
  - The floating buoy logo isn’t just decorative—it **metaphorically represents vigilance** (scanning "waters" for threats).  

### **2. Purposeful Minimalism**  
- **No Clutter, No Distractions**  
  - Sparse layouts (e.g., Detect screen’s single input field) force focus on **one task**: checking URLs.  
  - Iconography simplifies navigation (e.g., 🔍 for Detect, 📑 for Reports).  

### **3. Behavioral Design**  
- **Instant Feedback Loops**  
  - **Phishing alerts** use red + bold text to trigger immediate user caution.  
  - **Anonymous users** see locked features (e.g., greyed-out Reports tab) to incentivize sign-up.  

- **Adaptive Themes**  
  - Dark mode isn’t just aesthetic—it reduces eye strain during **nighttime security checks**.  

### **Why This Works**  
Every UI element serves Buoy’s mission:  
> *"Make threat detection effortless while teaching users to recognize risks."*  

From the **unmissable red alerts** to the **deliberately constrained workflows**, the design *embodies* security—not just describes it.  

---  
**Design = Defense**  
*Buoy proves that good UX isn’t just about looks—it’s about creating habits that protect users.*  

---

