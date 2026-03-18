Accessing Private GraphQL Posts
🧩 Lab Overview

This lab demonstrates how a misconfigured GraphQL API can expose private data.

Although the frontend hides private blog posts, the backend GraphQL endpoint still allows direct access to them. By leveraging schema introspection and querying hidden fields, it was possible to retrieve a secret password from a private post.

🎯 Objective

Identify hidden blog post

Retrieve the secret password

Solve the lab

🔎 Step 1 — Identify GraphQL Endpoint

Using Burp Suite, I intercepted requests while browsing the blog.

The following endpoint was discovered:

POST /graphql/v1

The frontend was sending this query:

{
  "query": "query getBlogSummaries { getAllBlogPosts { image title summary id } }",
  "operationName": "getBlogSummaries"
}
Observation

The frontend only requests limited fields (summary, id, etc.), which suggests that additional fields may exist but are not exposed in the UI.

🧠 Step 2 — Perform Schema Introspection

To understand the backend structure, I used GraphQL introspection:

{
  "query": "{ __type(name:\"BlogPost\") { fields { name } } }"
}

The response revealed additional fields not used by the frontend:

paragraphs

isPrivate

postPassword

This confirmed that sensitive fields were exposed in the schema.

🔍 Step 3 — Retrieve Private Post

The normal query:

getAllBlogPosts

did not return private posts.

However, I noticed missing post IDs:

Visible IDs:

1, 2, 4, 5

This suggested a hidden post with ID 3.

I queried it directly:

{
  "query": "query { getBlogPost(id: 3) { id title isPrivate postPassword paragraphs } }"
}

The response returned:

"isPrivate": true,
"postPassword": "y63b2zw0gy5ud9l0xfb5xftclu75l8nj"

This confirmed the existence of a private post accessible via direct query.

🔄 Technical Attack Flow Diagram
[ User Browser ]
        |
        | 1. Loads blog page
        v
[ Frontend ]
        |
        | 2. Sends limited GraphQL query
        |    getAllBlogPosts { id, title, summary }
        v
[ GraphQL API ]
        |
        | 3. Schema exposes hidden fields:
        |    - isPrivate
        |    - postPassword
        |    - paragraphs
        v
[ Attacker (Burp Repeater) ]
        |
        | 4. Performs introspection
        | 5. Identifies hidden fields
        | 6. Enumerates missing ID (3)
        | 7. Queries getBlogPost(id: 3)
        v
[ Private Post Retrieved ]
        |
        | 8. Extract password
        v
[ Lab Solved ]

![GraphQL Lab Screenshot](screenshots/Screenshot_2026-03-18_05-12-25.png)
🔐 Exploited Vulnerability

Broken Access Control in GraphQL

The backend:

Did not enforce authorization checks on private posts

Relied on frontend filtering

Exposed sensitive fields via introspection

This allowed direct access to restricted data.

💥 Impact

In a real-world application, this could result in:

Exposure of private content

Leakage of sensitive data

Bypass of role-based restrictions

Unauthorized access to confidential information

🛡️ How to Fix (Blue Team Perspective)

Disable GraphQL introspection in production

Enforce authorization checks in resolvers

Restrict access to private objects based on user roles

Avoid exposing sensitive fields unless necessary

Implement field-level access control
