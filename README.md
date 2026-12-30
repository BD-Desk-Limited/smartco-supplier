# SmartCo Supplier

The app for suppliers: the businesses on SmartCo that buy from them send purchase orders here.
Suppliers use it free; the businesses need the Premium plan (`supplier_app`).

- Next 16, React 19 with the React Compiler, Tailwind 4 (the theme is `tailwind.config.mjs`).
- Port **3003**: `npm run dev`.
- `.env.local`: `NEXT_PUBLIC_API_URL` (the backend, ending in `/api`). See `.env.example`.
- Backend: `Routes/supplierAppRoutes.js` (`/api/supplier-app`), `controllers/supplierApp/`,
  `utilities/supplierAuth.js`, models in `Models/supplier/`. Invite emails link to
  `SUPPLIER_APP_URL` (backend env, default http://localhost:3003). `SUPPLIER_CODE_LOG=1` on a
  computer prints codes and invite links in the backend's log instead of emailing them.

## Built so far (stage 1)

- Registering a supplier (the owner): email, a code, then the form. A supplier a business already
  added with that email is taken over.
- Signing in (email and password; 5 wrong passwords lock it for 15 minutes), forgotten password,
  sessions of 30 days from the last use.
- My profile: logo, name, phone, address, what you supply, About; your own name, phone and password.
- Staff: at most 10 people at a time; invites by email; switch off and on; hand the account over.
- Dashboard, Orders, My customers: in place, filled in by the next stages.

## Rules

- Never the browser's `confirm` or `alert`: `useConfirm()` from `src/components/Modal.jsx`.
- Lint with `npx eslint`; format with `npx prettier --write`.
# smartco-supplier
