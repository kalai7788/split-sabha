# Split Sabha

Split shared expenses in Indian rupees. Pick who paid and who shared each bill, then see who owes whom across the whole group.

## Run locally

Download `index.html` and open it in a modern browser with an internet connection. React and ReactDOM load from jsDelivr. No build step or account is required.

## Try a weekend trip

Start fresh and add Asha, Bala and Dev. Record ₹900 for a cab paid by Asha for all three. Add ₹240 for lunch paid by Bala for just Bala and Dev.

Bala owes Asha ₹180 and Dev owes Asha ₹420. The group can settle both expenses in two transfers.

## How it works

Each bill is divided equally in integer paise. Any remainder goes one paise at a time to participants in list order. The app offsets balances across bills and suggests transfers. It never moves money.

Download the text summary before refreshing or closing the page. Entries are held in memory only.
