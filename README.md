# ResQ: Dispute Prevention & Resolution Agent

ResQ helps D2C SMEs that sell online spot a customer they are about to lose over a late order, and suggests one fix to approve.

**By:** Saneeth Varma Rapolu, IIM Bangalore
**Track:** 01, Recover and Grow with AI

**Live prototype:** https://claude.ai/artifact/BXu4zYE18iVrbm1esH3ozM

![ResQ prototype](docs/prototype.png)

## What is here

| Item | File |
|---|---|
| Product note (one page) | [docs/ResQ_Product_Note.pdf](docs/ResQ_Product_Note.pdf) |
| Pitch deck (five slides) | [PDF](docs/ResQ_Pitch_Deck.pdf), [PowerPoint](docs/ResQ_Pitch_Deck.pptx) |
| AI build log | [Markdown](docs/AI_Build_Log.md), [PDF](docs/AI_Build_Log.pdf) |
| Prototype in one file | [prototype/index.html](prototype/index.html) |
| Prototype source, with the live model call | [prototype/claude-version](prototype/claude-version) |

## Run the prototype

Download `prototype/index.html` and open it in any browser. There is nothing to install. This version shows AI analyses that were saved in advance.

The version in `prototype/claude-version` can also call the model live, but only when it is hosted on Claude and the viewer is signed in.

## How it works

1. **Spot:** the order is late, the customer has written in, and the payment has no refund or dispute.
2. **Understand:** the model reads the chat and finds broken promises.
3. **Check:** code checks quotes, payment status and store limits.
4. **Decide:** the merchant approves, edits, rejects or stops the fix.

## Please note

This is a concept prototype, not an official Razorpay product. The store, people, courier, orders, chats and results are made up. Courier, WhatsApp and payment actions are simulated.
