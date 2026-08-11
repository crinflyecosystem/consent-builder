# Consent Builder (Zero Dependency Cookie Banner)

Consent Builder is a completely free, open-source, and privacy-compliant Cookie Consent Banner Generator. It allows you to build a highly customizable, beautiful cookie consent banner for your website with zero external dependencies.

## Features

- **Zero Dependencies**: Pure HTML, CSS, and Vanilla JavaScript. No React, jQuery, or external libraries required.
- **Two Integration Modes**:
  - **Global (Vanilla JS)**: Inject your tracking scripts directly into the banner's logic.
  - **Google Tag Manager (GTM)**: The banner automatically pushes consent events (`consent_analytics_granted`, `consent_marketing_granted`) to the GTM `dataLayer`.
- **Live Interactive Preview**: Test how your banner looks on both Desktop and Mobile viewports before exporting.
- **Granular Consent**: Users can independently accept or reject Analytics and Marketing cookies.
- **Privacy Compliant**: Default state blocks all tracking scripts until the user explicitly clicks "Save Choices" with toggles enabled.

---

## Getting Started

1. Download or clone this repository.
2. Open `index.html` in any modern web browser.
3. Use the sidebar to configure your tracking requirements and brand colors.
4. Preview the changes live on the right side.
5. Click **Copy Code** and paste the resulting snippet right after the opening `<body>` tag on your website.

---

## Mapping Your Tracking Tags (Vanilla JS Mode)

If you selected the **Vanilla JS** option, the generated code includes specific placeholder functions where you must paste your tracking codes (like Google Analytics or the Meta Pixel). 

Look for this specific section in the generated code:

```javascript
    loadAnalyticsScripts: function() {
        if (window.analyticsLoaded) return;
        
        /* ========================================================
           👉 MAP YOUR ANALYTICS TAGS HERE 
           ======================================================== 
           Example for Google Analytics (gtag.js):
           const script = document.createElement('script');
           script.src = 'https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX';
           document.head.appendChild(script);
           
           window.dataLayer = window.dataLayer || [];
           function gtag(){dataLayer.push(arguments);}
           gtag('js', new Date());
           gtag('config', 'G-XXXXXXXXXX');
        */
        
        window.analyticsLoaded = true;
    },
```

Delete the multi-line comment block and paste your actual tracking tags inside that function. The banner's logic will automatically execute your injected code only when the user has explicitly granted analytics consent.

---

## Google Tag Manager Mode (GTM)

If you use Google Tag Manager, you do not need to paste script tags manually. Instead, the banner will push custom events to the data layer.

To map this in GTM:
1. Go to your GTM Workspace.
2. Create two **Custom Event Triggers**:
   - `consent_analytics_granted`
   - `consent_marketing_granted`
3. Edit your tracking tags (e.g., your Google Analytics GA4 Configuration tag) and change their firing trigger from "All Pages" to the new "Analytics Granted" custom event trigger.

## License
MIT License. Free to use on personal and commercial projects.
