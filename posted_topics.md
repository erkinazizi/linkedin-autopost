# Posted Topics Log

Format: `YYYY-MM-DD | Topic | Card type | One-line summary`

<!-- The routine appends one line below after each successful post. -->
2026-07-24 | SwiftUI's new reorderable() / reorderContainer(for:) API (WWDC26/iOS 27) | code | Native drag-to-reorder now works in any container (grids, stacks), not just List.
2026-07-25 | App Store Connect's new "social media capabilities" age rating question (mandatory Sept 2026) | concept | Any app with a UGC feed now gets flagged 13+ unless disabled for under-13 users.
2026-07-26 | Swift's withDeadline (SE-0526, Swift 6.3) | code | New structured-concurrency API gives async work a composable absolute deadline, cancelling on timeout with CancellationError(.deadlineExpired).
2026-07-28 | Xcode 26.6 adds Google Gemini + Agent Client Protocol (ACP) | concept | Xcode now supports Gemini alongside Claude and Codex via a standardized ACP interface, positioning the IDE as AI-vendor-neutral.
2026-07-29 | @State becomes a compiler macro in Xcode 27 | code | Lazy initial-value evaluation means an @Observable model's init() now runs exactly once, even when the view struct is recreated.
2026-07-30 | Apple Upgrade device-leasing program with Klarna (launched July 28, 2026) | concept | Apple retired its in-house iPhone Upgrade Program for a Klarna-backed lease covering iPhone/Mac/iPad/Watch, outsourcing credit risk while potentially speeding hardware/OS churn.
2026-07-31 | SwiftUI swipeActionsContainer() lets swipeActions work outside List (iOS 27) | code | New modifier activates swipe-to-delete/archive gestures on any ScrollView/LazyVStack, ending the need to use List just for swipe actions.
2026-08-01 | Tim Cook's last earnings call as CEO; John Ternus takes over Sept 1, 2026 | concept | Apple's first hardware-engineering-led CEO succeeds an operations-led one, right as record services revenue meets a serious AI-driven chip supply crunch.
2026-08-02 | AsyncImage automatic HTTP caching (WWDC26/iOS 27) | code | AsyncImage now honors Cache-Control/ETag by default with no API change, but silently changing "always refresh" behavior for images without proper cache headers.
2026-08-03 | Lawsuit over fake Bitcoin wallet app kept on App Store after theft report | concept | Apple sued after a spoofed Sparrow Wallet clone, ranked in Apple's own curated crypto collections, stayed live past an $875K theft report and caused a second $840K loss.
2026-08-04 | SwiftUI toolbar visibilityPriority + ToolbarOverflowMenu (WWDC26/iOS 27) | code | New toolbar APIs let items self-triage as iPhone windows go resizable; priority only controls collapse order, not a visibility guarantee.
