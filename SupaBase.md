# Supabase for Hebden Bridge Chess Club

Supabase is being used to store the images for the gallery. The project itself is set up to fetch all images, so to add or remove images, do so via the [supabase website](https://supabase.com/).

***

## Supabase

This project uses the **free tier** of supabase. This means:

<img width="301" height="636" alt="image" src="https://github.com/user-attachments/assets/f34766d6-6136-4bb6-bce2-bd9d26ae091c" />

As a result, no payment details have been associated with supabase.

### GalleryImages Table

On [supabase](https://supabase.com/), there is one table: **GalleryImages**. It has row level security, and three columns:

1. id (uuid)
2. img_url (string)
3. img_alt (string)

The **id** is automatically generated. The **img_url** is a manually pasted link to the image in a related storage bucket, also on supabase. The **img_alt** is a manually written piece of alt text for the related image.

### gallery-images Storage Bucket

This bucket simply houses all images to be used in the gallery component. Each one has a generated URL that expires in **10 years**.