# Bharat Market — Production Starter (Hindi + English)

यह **production-oriented starter project** है, live deployed marketplace नहीं। Domain `bharatmarket.com` को खरीदना/verify करना और cloud services configure करना अभी बाकी है।

## Stack
- Next.js App Router + TypeScript
- Supabase Auth (phone OTP), Postgres, Storage
- Row Level Security (RLS)
- Free listings; no payment gateway in launch scope

## Local setup
1. Node.js 20+ install करें.
2. `npm install`
3. `.env.example` को `.env.local` नाम से copy करके Supabase URL और anon key भरें.
4. Supabase SQL Editor में `supabase/schema.sql` चलाएँ.
5. Supabase Authentication में Phone provider enable करें और SMS provider configure करें. India delivery, sender/template registration और SMS costs provider/region के हिसाब से हो सकते हैं.
6. Storage में SQL द्वारा `listing-photos` public-read bucket बनता है; policies schema में हैं.
7. `npm run dev` चलाएँ और `http://localhost:3000` खोलें.
8. `npm run build` से production build verify करें.

## Deploy
- GitHub private repository बनाकर code push करें.
- Vercel में project import करें; environment variables सेट करें.
- Supabase Auth URL Configuration में production Site URL और redirect URLs add करें.
- Domain registrar से `bharatmarket.com` खरीदें/transfer करें, फिर Vercel के बताए DNS records लगाएँ. Domain availability इस package से verify नहीं की गई.
- SSL/DNS verify करें; launch से पहले backup, monitoring, rate limits और email/support details set करें.

## Admin approval
नए ads `pending` status में आते हैं; public homepage सिर्फ `active` ads दिखाता है. Admin approval को सुरक्षित तरीके से Supabase Dashboard/SQL के trusted admin workflow से करें. किसी भी हालत में service-role key browser में न रखें. आगे के चरण में role-protected admin panel बनाना चाहिए; इस starter में public admin UI नहीं है.

## Included
- Homepage, categories, search, active listings
- Phone OTP login
- Listing creation with optional image
- My Ads page
- Listing detail page
- Find Friends, send/accept friend requests
- Message Requests: recipient approval required before chat access
- Discover and join public community groups
- SQL schema, indexes, RLS and Storage policies

## Not yet included (required before public launch)
- Full real-time chat UI, favorites, group posts/moderation, admin UI
- Automated moderation, report/block flows, spam and abuse rate limits
- Vehicle RC/insurance/permit verification workflow
- Privacy policy, terms, prohibited goods policy, grievance/support process
- Accessibility, SEO metadata per listing, analytics, backups and load/security testing
- Real SMS OTP testing with India numbers and end-to-end test suite

## Important safety / legal
Marketplace is free and does not process payments in this release. Do not collect Aadhaar or unnecessary sensitive data. Ask sellers to avoid posting personal documents publicly. Consult qualified Indian legal/compliance professionals for applicable IT, consumer, privacy, intermediary, motor-vehicle and tax requirements before launch.

## Social layer
Run the updated `supabase/schema.sql` in your Supabase project. Friends and message requests are stored in Postgres with RLS. Message records are readable/writable only after the recipient accepts the request. The current release includes request management and community discovery/joining; the real-time conversation screen, push notifications, group posting, member search by interests and admin moderation are follow-on implementation items.
