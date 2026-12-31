# Run Apple App Store + Reviews without code

1. Open [Apple App Store + Reviews on Apify](https://apify.com/adrisin/apple-appstore-intel?utm_source=github&utm_medium=satellite_repo&utm_campaign=apple_appstore_reviews).
2. In the **Input** tab, choose **Mode** = `reviews`.
3. Add one or more numeric Apple App IDs under **App IDs** (for example `284882215`) and set **Country** (`us`, `gb`, `de`, `es`, `fr`, `jp`).
4. Set **Max items** to `2` for a `$0.00205` smoke check or `100` for a `$0.10005` ASO sample.
5. Click **Start**, wait a few seconds for the run to finish, then open the **Output / Dataset** tab and click **Export** (`CSV`, `Excel` or `JSON`).

Tip: Apify's Free plan provides $5/month of prepaid usage with no credit card required, and you can set a hard spend cap in **Run options → Max total charge**.
