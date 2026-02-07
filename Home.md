flowchart TD
    A([Start]) --> B[Customer Inquiry<br/>Phone / Website / Email]

    B --> C{Was Intake Form Submitted?}
    C -- No --> D[Direct Customer to<br/>Submit Intake Form]
    D --> C

    C -- Yes --> E[MPH Team Receives Email Alert<br/>Info Saved to Shared Drive]

    E --> F[MPH Team Reviews Request<br/>(Zara within 24–48 hrs)]

    F --> G[Check Google Scheduler<br/>MPH Availability]

    G --> H{Hall Available?}

    H -- No --> I[Inform Customer<br/>Hall Not Available<br/>Lead Closed]
    I --> Z([End])

    H -- Yes --> J[Zara Calls Customer<br/>(Up to 2 Attempts)]

    J --> K[Collect Missing Event Details<br/>Offer Walkthrough]

    K --> L[Meeting / Walkthrough<br/>Virtual or In-Person]

    L --> M[Explain Packages, Pricing,<br/>Vendors & $500 Deposit]

    M --> N{Customer Interested?}

    N -- No --> O[Close Lead]
    O --> Z

    N -- Yes --> P[Email Details to Sister Ambreen]

    P --> Q[Generate $500 Invoice<br/>via Stripe]

    Q --> R{Payment Completed?}

    R -- No --> Z

    R -- Yes --> S[Notify Operations]

    S --> T[Sidra Blocks Date<br/>on Google Calendar]

    T --> U[Zara Initiates Contract<br/>via DocuSign]

    U --> V[Customer Reviews & Signs<br/>Contract]

    V --> W[Contract Sent to<br/>Rehan Bhai for Signature]

    W --> X[Rehan Bhai Signs Contract]

    X --> Y[Executed Contract Sent<br/>to Customer & Saved to Drive]

    Y --> Z([End])
