# Step 3: Get access to Ads Manager

**Goal:** know exactly which ad account, Facebook Page and Instagram account to use, and get the posters into the ad account.

## Do
1. `ads_get_ad_accounts`: list the accounts. Show name, ID, currency and status, and ask which one to use (recommend the one already used for this brand).
2. Record the **currency offset** and the **minimum daily budget**; budgets are sent in the smallest unit (paise for INR).
3. `ads_get_ad_account_pages` / `ads_get_user_pages`: pick the brand's Page. Check that the lead ads terms are accepted (needed for instant forms).
4. `ads_get_ig_accounts`: pick the Instagram account that matches the brand.
5. **Upload the posters:**
   - First try `ads_create_upload_url`, then upload, then `ads_finalize_upload`.
   - If that isn't available, use `ads_creative_upload_media` (an upload box the user drops files into) and ask them to send back the image hashes.
6. Verify with `ads_get_ad_images` (hashes → name, 1080×1350, ACTIVE).

## If something is missing
- No ad account or payment method: send them to Meta Business Settings → Ad accounts and Billing, then wait.
- Page not connected to the business: Business Settings → Pages → Add.
- Lead ads terms not accepted: the Page admin accepts them at facebook.com/ads/leadgen/tos.

## Output
Ad account ID, Page ID, Instagram user ID, and one image hash per poster.
