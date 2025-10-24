# Hanseníase - Mobile App

[![Google Play](https://img.shields.io/badge/Google%20Play-Available-green.svg)](https://play.google.com/store/apps/details?id=com.ltia.hanseniase)
[![Apple Store](https://img.shields.io/badge/Apple%20Store-Available-blue.svg)](https://itunes.apple.com/us/app/hansen%C3%ADase/id1432967872?l=pt&ls=1&mt=8)

## 📱 About

**Hanseníase** is a mobile application designed to assist health professionals in the diagnosis and care of patients with suspected Hansen's disease (leprosy). The app provides essential information for tracking dermatoneurological symptoms and serves as a comprehensive reference tool for healthcare workers.

### Key Features

- **Educational Content**: Comprehensive information about Hansen's disease, its causes, and symptoms
- **Visual References**: High-quality images showing different types of lesions and nerve involvement
- **Interactive Videos**: Step-by-step video demonstrations of dermatoneurological examinations
- **Symptom Tracking**: Tools for identifying and documenting signs and symptoms
- **Clinical Guidelines**: Evidence-based recommendations for suspected cases
- **Offline Access**: Works without internet connection for field use

### App Sections

1. **What is Hansen's Disease?** - Basic information about the disease
2. **Signs and Symptoms** - Visual guide to identifying lesions and nerve involvement
3. **What to do when suspecting?** - Clinical examination procedures and referral guidelines
4. **Educational Videos** - Interactive demonstrations of examination techniques
5. **References** - Scientific literature and resources

## 🏥 Target Audience

- Healthcare professionals
- Nurses
- Medical students
- Public health workers
- Community health agents

## 🛠️ Technology Stack

- **Framework**: Ionic 3
- **Frontend**: Angular 5
- **Language**: TypeScript
- **Platform**: Cross-platform (Android & iOS)
- **Storage**: Ionic Storage
- **Video Player**: Ionic Native Video Player
- **Image Viewer**: Ionic Image Viewer

## 📋 Prerequisites

- Node.js (v8.x or higher)
- npm or yarn
- Ionic CLI
- Cordova CLI
- Android Studio (for Android development)
- Xcode (for iOS development)

## 🚀 Getting Started

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd app-hanseniase
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Install Ionic CLI globally** (if not already installed)
   ```bash
   npm install -g ionic@3
   ```

### Development

1. **Run the app in development mode**
   ```bash
   ionic serve
   ```

2. **Run on Android device/emulator**
   ```bash
   ionic cordova run android
   ```

3. **Run on iOS device/simulator**
   ```bash
   ionic cordova run ios
   ```

### Building for Production

1. **Build for Android**
   ```bash
   ionic cordova build android --prod
   ```

2. **Build for iOS**
   ```bash
   ionic cordova build ios --prod
   ```

## 📱 App Structure

```
src/
├── app/                    # Main app component and module
├── pages/                  # App pages/screens
│   ├── home/              # Home screen
│   ├── about/             # About page
│   ├── videos/            # Educational videos
│   ├── how-to-use/        # App tutorial
│   └── ...
├── providers/             # Services and data providers
├── assets/                # Images, videos, and other resources
│   ├── imgs/             # Medical images
│   ├── videos/           # Educational videos
│   └── icon/             # App icons
└── theme/                # App styling
```

## 👥 Development Team

### Developers
- **Developer**: Carolina Junqueira Ferreira
- **Designer**: Daniel Nichiata

### Research Team
- **Project Coordinator**: Lúcia Yasuko Izumi Nichiata – Department of Public Health Nursing - EEUSP
- **Researchers**: Bruna Duarte Canci, Érica Gomes Pereira e Karen Namie Sakata-So – Department of Public Health Nursing - EEUSP
- **Technical Consultancy**: Maria Ângela Bianconcini Trindade e João de Magalhães Avancini Ferreira Alves – Dermatology Clinic Division - HCFMUSP

### Institution
This project was developed by **LTIA (Applied Information Technology Laboratory)** at **UNESP (São Paulo State University)** in collaboration with students from the **School of Nursing (USP)**.

## 📚 Educational Content

The app includes:

- **Disease Information**: Comprehensive details about Hansen's disease
- **Clinical Images**: Visual examples of different lesion types
- **Examination Videos**: Step-by-step demonstrations for:
  - Hand examinations (muscle strength and sensitivity tests)
  - Foot examinations (muscle strength and sensitivity tests)
  - Eye examinations (dermatoneurological tests)
- **Clinical Guidelines**: Evidence-based recommendations for diagnosis and referral

## 📖 Publications & News

- [USP Journal Article](https://jornal.usp.br/universidade/aplicativo-auxilia-profissionais-da-saude-no-diagnostico-de-hanseniase/)

## 📄 License

This project is developed for educational and healthcare purposes. Please refer to the institution's guidelines for usage rights.

## 🤝 Contributing

This is a research project developed by academic institutions. For contributions or inquiries, please contact the development team through the LTIA laboratory.

## 📞 Support

For technical support or questions about the app, please contact:
- **Email**: developer@ltia.fc.unesp.br
- **Website**: www.ltia.fc.unesp.br

---

**Note**: This application is designed for healthcare professionals and should be used as a supplementary tool in clinical practice, not as a replacement for professional medical judgment.


