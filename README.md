# 🌸 Saheli

the world doesn’t need another app. it needs trust. it needs safety. it needs **saheli**.  

we’ve all seen women compromise freedom for safety—taking longer routes, sharing live locations, clutching phones like lifelines. and yet, when danger strikes, tech usually reacts too late.  

saheli flips that. it’s not just an app. it’s a wearable dashcam, an ai safety network, and a donation engine all in one. built for women. built to protect. built to empower.  

---

## what it is

a pin-sized device with a camera that works like a human dashcam.  
a mobile app that connects, alerts, and guides.  
an ecosystem that compounds into trust, community, and freedom.  

---

## how it works

the hardware is simple but powerful: esp32-cam with night vision, local storage, secure cloud uploads, a trust light to signal recording, a buzzer for sos, and haptic alerts when things go wrong.  

the mobile app completes the loop: start or stop recording, trigger sos with a tap or a voice, share live location, choose safer routes, and send alerts to trusted contacts.  

when sos goes off, family, friends, and even nearby saheli users get notified instantly. danger becomes visible. safety becomes collective.  

![Map of the four buttons on the SOS screen. SOS vibrates the phone, sounds the buzzer and counts down five seconds, then shows Emergency Alert Sent. Share Location shows Location Shared. Call Emergency and Find Nearby Help show Feature Coming Soon. All four paths stop on the phone's side of a river. Emergency contacts and emergency services are on the far side: no message, call or location is sent.](docs/images/sos-stays-on-phone.png)

***In this prototype the SOS alert is simulated.** The app says the alert was sent, but no contact, message, call or location leaves the phone, and cancelling hides the countdown without stopping that message. Do not rely on it in an emergency: call your local emergency number.*

---

## what makes it different

anyone can add an sos button. anyone can plot maps. anyone can build donation forms.  
but **saheli stacks what others separate**.  

- human dashcam with esp32-cam + night vision  
- safest route navigation powered by community ratings  
- fake call mode to deter attackers  
- ai noise detection for screams, panic words, “bachao”  
- geo-fencing that alerts when entering unsafe zones  
- purchase-to-donation model: every 10 devices fund 1 for ngos  
- blockchain-backed ngo transparency with geotagged proof of delivery  

it’s not about fighting for the peak in one skill. it’s about owning the intersection. hardware + software + social movement.  

---

## accessibility

safety should never depend on literacy or language.  
so saheli speaks through vibrations, haptics, and voice.  

- english at launch, hindi in the pipeline  
- voice input like “saheli, help me” to trigger sos  
- large-icon simplified ui for lower literacy users  
- distinct haptic patterns for sos, low battery, incoming calls  
- visual + audio alerts so nothing goes unnoticed  

---

## security & privacy

safety is useless without privacy. saheli protects both.  

- end-to-end encrypted cloud storage  
- local + cloud recording for redundancy  
- tamper-proof data transfers  
- full user control: delete whenever you choose  

---

## social impact

this isn’t just tech—it’s a movement.  

every 10 purchases gift 1 device to an ngo.  
donors see geotagged proof of delivery, verified on blockchain.  
ngos share stories and updates back with the community.  
the app tracks your impact: *“your purchase helped donate 0.1 of a device.”*  

safety becomes not just personal but communal.  

---

## hackathon-ready prototype

phase 1 is app-only:  
use the phone camera as a stand-in, sos button, safe route navigation, donation module, ai noise detection simulated.  

![Layers of cut paper showing what each of the six tabs does. Working on the phone: Emergency vibrates, buzzes and counts down; Community counts alerts for four filters; AI Assistant matches words to fixed replies; Profile saves dark mode. Sample content: three routes, four reports, three delivery reports and the profile counts. Not built yet: sending alerts, sharing location, calls, route search and navigation, filtering and reporting alerts, AI answers, payments, device gifts, contact, location and privacy settings, and hiding samples.](docs/images/what-each-tab-does.png)

*What each tab does in the current code. Routes, reports, deliveries and totals are sample values written into the code, not live data. The app does not use the camera, microphone, a map or a server yet.*

![Six stacked layers of keywords checked in order: unsafe or walking alone, route or destination, emergency or contact, harassment or uncomfortable, help or advice, then a general reply. What should I do if I feel unsafe walking alone stops at the first layer. I feel uncomfortable on this route stops at the second and never reaches the harassment layer, which also fits. Someone is following me matches nothing and gets the general reply.](docs/images/assistant-keyword-order.png)

*How the assistant tab picks a reply: fixed text chosen by the first keyword found, with no AI model. The first message is a suggestion built into the app; the other two are examples run through the app's own function.*

phase 2 brings in hardware:  
esp32-cam pin with night vision, trust light, buzzer, haptic alerts, cloud uploads synced with the app.  

---

## the stack

react native with expo.  
typescript for structure.  
tailwind for styling.  
esp32-cam for wearable hardware.  
firebase/aws for cloud.  
maps + payments apis for navigation and donations.  
blockchain layer for ngo transparency.  

---

## how to run

clone the repo.  
install dependencies.  
run it with expo.  

```bash
git clone https://github.com/Darshcmd/SaheliApp.git
cd SaheliApp
npm install
npx expo start

