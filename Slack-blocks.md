Blocks are encoded as json and included in a vendor tag `irccloud.com/slack-blocks`

Here are the subset of block types/elements/objects supported in the web client:

# Divider
https://docs.slack.dev/reference/block-kit/blocks/divider-block/

Rendered as `<hr>`

# Image (block and element)
https://docs.slack.dev/reference/block-kit/blocks/image-block/ and
https://docs.slack.dev/reference/block-kit/block-elements/image-element/

* image_url
* image_width
* image_height
* image_bytes
* alt_text
* title (text object)

Rendered as an image in various ways depending on context

# Text (object)
https://docs.slack.dev/reference/block-kit/composition-objects/text-object/
* text
* text_emoji (added field that includes offsets where text should be replaced with custom slack emoji - not the same as the "emoji" field in the linked API docs)

# Rich text
https://docs.slack.dev/reference/block-kit/blocks/rich-text-block/

Renders as various formatted text elements (bold/italic/lists/etc)

# Context
https://docs.slack.dev/reference/block-kit/blocks/context-block/

Renders image and text elements

# Call
Deprecated, can't find docs for this anymore
## 
* call.v1.app_icon_urls.image_48
* call.v1.name
* call.v1.date_start
* call.v1.display_id
* call.v1.join_url

Renders as call info and a button that links out to slack

# Section
https://docs.slack.dev/reference/block-kit/blocks/section-block/

* text (object)
* fields (array of text objects)
* accessory (another block element - only image element rendered)

Render objects/elements as an attached section

# Table
https://docs.slack.dev/reference/block-kit/blocks/table-block/

* rows (array of columns)
* row[i].type=raw_text (column is a text object)
* row[i].type=rich_text (column is a rich text block)

Renders as a `<table>`
