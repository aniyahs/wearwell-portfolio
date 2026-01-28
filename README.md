# wearwell-portfolio (Backend Portfolio)

WearWell is a full-stack wardrobe management app that lets users upload clothing images, automatically predict tags using a computer vision model, and generate outfit/wardrobe insights. 
This repository is a **portfolio-focused backend showcase** highlighting API design, data modeling, and ML integration. 

> Note: Secrets, production credentials, and large model artifacts are intentionally excluded. 

---

## Highlights
- Flask backend with modular route structure (uploads, wardrobe items, tag prediction, outfit generation)
- ML-powered auto-tagging pipeline (image-preprocessing -> inference -> predicted tags)
- MonogoDB-backed data model for users and wardrobe items 
- Firebase used for image storage (integration shown without exposing keys)

---

##Tech Stack 
**Backend:** Python, Flask 
**Database:** MongoDB
**ML:** MobileNetV2 (custom-trained), image preprocessing pipeline
**Storage/Services:** Firebase (image storage)
**Deployment (original project):** (Optional: Render / Cloud Functions / etc.)

## Core Features
- **Image Upload:** Upload clothing images and store them in Firebase
- **Auto-Tagging:** Predict clothing tags from uploaded images
- **Wardrobe Management:** Create/read/update/delete wardrobe items
- **Outfit Generation:** Generate outfits from wardrobe inventory (rules/logic-based)

---

## API Overview

### Upload 
- `POST /photos` - Upload an image and return storage URL + metadata 

### Tag Prediction
- `POST /tags` - Predict tags for an image (URL or uploaded file)

### Wardrobe Items
- `GET /<item_id>` - List items 
- `POST /add-item` - Create item 
- `PUT /<item_id>` - Update item 
- `DELETE /delete/<item_id>` - Delete item 

---

## How the ML Tagging Works
1. **Input**: user uploads an image (or provides image URL)
2. **Preprocessing**: resizing/normalization in `utils/image_preprocessing.py`
3. **Inference**: model predicts category/tags in `routes/predict_tags.py` (or a service layer)
4. **Output**: predicted tags + confidence scores returned to the client
5. (Optional) tags saved to the wardrobe item record in MongoDB




