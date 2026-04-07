# Fitness-Influencer-Coaching-Platform-Database-Design

This repository contains the Database Design for a Fitness Influencer Coaching Platform. This system is designed for fitness professionals to manage their personal coaching business, allowing them to track client progress, sell structured workout plans, and manage recurring coaching subscriptions.

The entities in the database design are as follows:

1. Trainers: The core entity representing the influencers/coaches.
2. Clients: The users receiving coaching or purchasing products.
3. Plans: One-time purchase digital products (e.g., "12-Week Transformation").
4. Subscriptions: Recurring service tiers (e.g., Monthly VIP Coaching).
5. Purchased_plans: A join table tracking specific plan sales and expiry dates.
6. Client_subscriptions: A join table managing active memberships and renewal statuses.
7. Consultations: Scheduled 1-on-1 meetings or video calls between trainers and clients.
8. Check_ins: Periodic progress tracking logs (weight, measurements, and notes).
9. Payment: A centralized log for all financial transactions.

The functionalities depicted in the database design are:

1. Multi-Product Support: Clients can purchase multiple one-time Plans and simultaneously hold active Subscriptions.
2. Trainer Management: Trainers can manage multiple clients, with their performance tracked through experience points and ratings.
3. Progress Tracking: Dedicated Check-ins allow clients to log physical metrics (weight and body measurements) while trainers provide feedback via text notes.
4. Meeting Scheduling: Consultations include status tracking (Pending, Completed, etc.) and store meeting links for virtual sessions.
5. Tiered Membership: Subscriptions are divided into categories (Basic, Advanced, VIP) with distinct start and renewal pricing.
6. Access Control: The design includes expiry_date for plans and isActive booleans for subscriptions to manage content access programmatically.
7. Transaction Logging: A separate Payment entity tracks every transaction linked to a client for easy financial auditing.

The exported diagram image is included in the root of this repository.
