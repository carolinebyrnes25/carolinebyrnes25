# Holiday List

I wanted to send our family one list of things we actually needed for our son. After buying a gift, relatives mark it purchased so everyone else can see what’s taken and we don’t end up with duplicates.

[Try the registry](https://carolinebyrnes25.github.io/carolinebyrnes25/registry/) or [browse the demo code](index.html). There is no account setup.

![Gift registry preview with illustrated gift cards and owner controls](preview.png)

## Design choices

Parents choose items, sizes and links. Relatives can browse freely, buy from the store and come back to mark their purchase. Try changing the guest in the preview to see how a different relative sees the same list. The real list is shared across devices. This example works in one tab.

[Compare the guest and owner screens](https://carolinebyrnes25.github.io/carolinebyrnes25/#holiday)

## Try it

1. Mark a gift purchased. It becomes unavailable until you undo the purchase.
2. Open **Books**, mark the storybook set purchased, then switch guests. Only the person who marked it can undo the purchase.
3. Choose **Try owner controls** to rename a gift or hide it. Reset restores the original list.

## How it works

A gift stays visible with a Purchased badge so you can tell what another relative has already picked. Owner controls edit the same in-memory catalog that visitors see. The fictional list uses local teddy bear illustrations. It never sends the guest’s choices to a server. Each tab has an independent copy.

The full registry uses React, TypeScript and a Cloudflare Worker backed by D1. The server checks capacity when recording a claim so two visitors cannot both claim the last item. The demo simulates the flow in one tab.
