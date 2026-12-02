HRUTHEEKA - PERSONAL BRAND WEBSITE (editorial redesign)
=======================================================

IN THIS FOLDER
  index.html                   the complete website (keep it at the root)
  images/hrutheeka.jpg         main portrait (home + About)
  images/hrutheeka-avatar.jpg  small round photo (Instagram card, WhatsApp popup)
  images/project-prime.jpg     screenshot: Prime Multi Speciality Hospital website
  images/project-personal.jpg  screenshot: this website
  README.txt                   this guide

VIEW IT
  Extract the zip and double-click index.html.

EDIT YOUR DETAILS (open index.html in Notepad, search for "CONFIG")
  email, phone, phoneText, whatsapp - your contact details
  instagramName - shown as "Hrutheeka Achari"
  instagramUrl  - your Instagram profile link (currently
                  https://www.instagram.com/hrutheeka_achari/)

PROJECTS (search for "PROJECTS")
  Five projects are listed. For each one:
    url:   the live website link  -> shows a "View Website" link
    image: a screenshot, e.g. "images/project-palle.jpg" (save it in the images
           folder first). Leave "" to show an editable placeholder.
  Prime Multi Speciality Hospital and HRUTHEEKA already use real screenshots.
  Add the others when you have them. Do not add projects you have not built.

TESTIMONIALS (search for "TESTIMONIALS")
  {name:"Client name", text:"Their genuine review"},
  The Testimonials section is hidden until you add at least one real review.

DARK / LIGHT MODE
  The sun/moon button in the menu switches the cream sections between light and
  dark. It remembers the visitor's choice.

3D AND MOTION
  The home portrait has layered 3D depth that follows the mouse, and project
  previews tilt on hover. All motion switches off for visitors who prefer
  reduced motion.

WHATSAPP AND FORM
  The floating WhatsApp bubble opens a chat popup. The enquiry form opens
  WhatsApp (or your email app) with the message ready to send. Nothing is
  stored on the website.

DEPLOY (free)
  Netlify: go to app.netlify.com/drop and drag the whole folder in.
  GitHub: upload index.html and the images folder to a repository, then connect
  it to Netlify or Cloudflare Pages.
  Keep index.html and the images folder together at the root.

SOCIAL SHARING PREVIEW
  After you have your domain, change og:image in index.html to the full address
  of your photo, e.g. https://yourdomain.com/images/hrutheeka.jpg
