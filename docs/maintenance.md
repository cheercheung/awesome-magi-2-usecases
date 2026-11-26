# Gallery maintenance

`data/content-layout.json` records the public case numbers, categories, file slugs, links and prompt fingerprints. `data/ingested_tweets.json` groups cases under the original source post. One post can support separate cases when it has distinct, identifiable videos.

Start with the source video, original post and posting account. Check model attribution and use stable case numbers and file slugs. Preserve published prompts byte-for-byte, including their original language. Put translation around the prompt block.

Add or update English first. Then update the 10 translations with the same case order, preview, original source, video and return paths. Check three-column rows and category counts. Verify that the video plays, GitHub displays each image, and the menu and detail links resolve.

The automated check is `verify_localized_readmes.py --repo <checkout> --shape prompt --inventory <reviewed-inventory>` from the model repository pipeline. Run it with the reviewed source inventory, then inspect the GitHub rendering on desktop and at a narrow width.
