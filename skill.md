Community Engagement Replies
A skill that autogenerates thoughtful reply comments for Web3 and NEAR Protocol community posts on Twitter/X, Telegram, and Discord.

Overview
Given a post or message from the Web3/NEAR ecosystem, this skill generates 3 reply options designed to drive meaningful engagement:

Hype/Supportive - Enthusiastic, positive reinforcement
Informative - Adds value with facts, context, or insights
Question-Based - Drives conversation with thoughtful questions
Frontmatter
Copyname: community-engagement-replies
version: 1.0.0
description: Generate thoughtful reply comments for Web3 and NEAR Protocol community posts
author: AI Assistant
keywords: [web3, near, community, engagement, twitter, telegram, discord, social]
category: community
platforms: [twitter, telegram, discord]
output_format: json
Tone Guidance
General Principles
Authentic: Sound like a real community member, not a bot
Concise: Get to the point quickly (especially for Twitter)
Respectful: Always maintain positive community norms
On-Topic: Stay relevant to the original post
Value-Add: Each reply should contribute something meaningful
Platform-Specific Rules
Twitter/X
Character Limit: Keep replies under 280 characters when possible
Hashtags: Use 1-2 relevant hashtags max (#NEARProtocol, #Web3, #NearEcosystem)
Mentions: Include @mentions sparingly and only when relevant
Emoji: Use 1-3 emoji to add personality
Thread Awareness: If replying to a thread, acknowledge the context
Telegram
Length: Can be longer than Twitter (2-4 sentences ideal)
Format: Markdown supported (bold, italics, code blocks)
Emoji: 2-5 emoji acceptable
Links: Safe to include links to resources, docs, or related posts
Tone: More casual, conversational
Discord
Format: Support for code blocks, mentions, and rich formatting
Channels: Adapt tone based on channel type (general vs. dev vs. support)
Length: Flexible, but concise is still preferred
Emoji: Discord-specific emoji and reactions welcome
Context: Reference other messages or roles when relevant
NEAR Protocol Specific Guidance
When replying to NEAR-related content, consider:

Technical Accuracy: Understand basic NEAR concepts (sharding, Nightshade, smart contracts, NEAR Account Model)
Ecosystem Awareness: Know major projects (Burrow, Ref Finance, Paras, Mintbase, etc.)
Developer Focus: Highlight developer experience, tooling, and grants when relevant
Community Culture: NEAR community values openness, collaboration, and builder support
Reply Templates by Type
Hype/Supportive Replies
"This is incredible! 🔥 The [topic] space is moving so fast and NEAR is leading the way!"
"Love seeing this! The community is going to go crazy for [specific detail] 💚"
"Finally someone talking about [topic]! This is exactly what we need 🚀"
Informative Replies
"Great point! For anyone unfamiliar, [brief explanation]. This matters because [impact]."
"Interesting! This reminds me of [related concept/event]. The key difference is [distinction]."
"Thanks for sharing! A quick context note: [fact]. This aligns with [recent news/development]."
Question-Based Replies
"This is fascinating! What do you think will happen when [related event/development]?"
"Love this direction! How do you see this impacting [specific use case/community]?"
"Great insight! I'm curious - what's the biggest challenge you've seen with [topic]?"
Usage
Input Format
The skill accepts a post/message object:

Copy{
  "content": "The text of the original post or message",
  "platform": "twitter|telegram|discord",
  "context": {
    "topic": "optional topic classification",
    "author_mention": "optional @mention or username",
    "is_thread": true/false,
    "sentiment": "positive|neutral|negative|technical|announcement"
  }
}
Output Format
Returns a JSON object with three reply options:

Copy{
  "replies": {
    "hype": {
      "content": "The hype/supportive reply text",
      "character_count": 145,
      "emoji_count": 2
    },
    "informative": {
      "content": "The informative reply text",
      "character_count": 267,
      "sources": ["optional reference sources"]
    },
    "question": {
      "content": "The question-based reply text",
      "character_count": 198,
      "engagement_type": "open_ended|multiple_choice|future_focused"
    }
  },
  "metadata": {
    "platform_optimized": "twitter|telegram|discord",
    "tone_match": "high|medium|low",
    "timestamp": "ISO 8601 timestamp"
  }
}
Examples
Example 1: Twitter - NEAR Partnership Announcement
Input:

Copy🚀 Exciting news! NEAR Protocol partners with MajorDeFiProtocol to bring cross-chain liquidity to the ecosystem! #NEARProtocol #DeFi
Output:

Copy{
  "replies": {
    "hype": {
      "content": "This is HUGE! 🔥 Cross-chain liquidity on NEAR is exactly what DeFi needs. The ecosystem is unstoppable! 💚🚀 #NEARProtocol",
      "character_count": 142,
      "emoji_count": 4
    },
    "informative": {
      "content": "Great announcement! For those unfamiliar, this means users can now move assets between chains without bridges. NEAR's async bridging makes this seamless. Big win for UX! 🎯",
      "character_count": 203,
      "sources": ["NEAR Docs - Cross-Chain"]
    },
    "question": {
      "content": "Exciting times! 🎉 Which other protocols do you think should prioritize NEAR integration next? Curious about the roadmap! 👀",
      "character_count": 156,
      "engagement_type": "open_ended"
    }
  }
}
Example 2: Discord - Developer Question
Input:

CopyHey everyone, I'm trying to deploy my first smart contract on NEAR testnet. Getting errors with the build command. Any tips?
Output:

Copy{
  "replies": {
    "hype": {
      "content": "Welcome to the NEAR dev family! 🎉 First contract deployments are a rite of passage - you got this! The community is here to help 💚",
      "character_count": 151,
      "emoji_count": 2
    },
    "informative": {
      "content": "Common issues: 1) Check your `near-cli` version (needs to be latest), 2) Verify your `package.json` build script, 3) Make sure NODE_ENV is set. The [NEAR Docs](https://docs.near.org) have a great troubleshooting section!",
      "character_count": 267,
      "sources": ["NEAR CLI Docs", "NEAR Developer Portal"]
    },
    "question": {
      "content": "Welcome! 👋 What specific error message are you seeing? And are you using `near-cli`, `near-cli-rs`, or another tool? That'll help us narrow it down!",
      "character_count": 178,
      "engagement_type": "diagnostic"
    }
  }
}
Example 3: Telegram - Ecosystem Discussion
Input:

CopyJust discovered Paras marketplace on NEAR. The NFT collection features are amazing! Anyone else using it for digital art?
Output:

Copy{
  "replies": {
    "hype": {
      "content": "Paras is absolutely fire! 🔥 The NEAR NFT ecosystem is so underrated. Digital art on NEAR hits different 💚🎨",
      "character_count": 134,
      "emoji_count": 3
    },
    "informative": {
      "content": "Paras is one of the flagship NFT platforms on NEAR! They've done amazing work with collection drops and creator royalties. If you like Paras, also check out Mintbase for more customizable storefronts. The NEAR NFT standard is super creator-friendly! 🎨",
      "character_count": 278,
      "sources": ["Paras Marketplace", "Mintbase"]
    },
    "question": {
      "content": "Paras is awesome! 🎨 What kind of digital art are you most interested in? Generative, photography, or maybe 1/1 pieces? Always looking to discover new creators in the NEAR space!",
      "character_count": 201,
      "engagement_type": "community_building"
    }
  }
}
Configuration
Optional Settings
Copysettings:
  max_character_counts:
    twitter: 280
    telegram: 4096
    discord: 2000
  default_emoji_count:
    hype: 3
    informative: 1
    question: 2
  include_sources: true
  tone: "friendly" # or "professional", "casual", "enthusiastic"
Best Practices
Always review before posting: AI-generated content should be human-reviewed
Adapt to context: The same reply won't work for every platform or audience
Stay current: Keep up with NEAR announcements and ecosystem developments
Be genuine: Authenticity builds trust in the community
Follow platform rules: Each platform has its own community guidelines
Contributing
Contributions welcome! Please follow these guidelines:

Add new reply templates for emerging topics
Update platform-specific rules as platforms evolve
Improve NEAR ecosystem knowledge base
Submit examples of successful engagement
License
MIT License - See LICENSE file for details

name: community-engagement-replies version: 1.0.0 description: Generate thoughtful reply comments for Web3 and NEAR Protocol community posts author: AI Assistant keywords: [web3, near, community, engagement, twitter, telegram, discord, social] category: community platforms: [twitter, telegram, discord] output_format: json
Community Engagement Replies
A skill that autogenerates thoughtful reply comments for Web3 and NEAR Protocol community posts on Twitter/X, Telegram, and Discord.

Overview
Given a post or message from the Web3/NEAR ecosystem, this skill generates 3 reply options designed to drive meaningful engagement:

Hype/Supportive - Enthusiastic, positive reinforcement
Informative - Adds value with facts, context, or insights
Question-Based - Drives conversation with thoughtful questions
Tone Guidance
General Principles
Authentic: Sound like a real community member, not a bot
Concise: Get to the point quickly (especially for Twitter)
Respectful: Always maintain positive community norms
On-Topic: Stay relevant to the original post
Value-Add: Each reply should contribute something meaningful
Platform-Specific Rules
Twitter/X
Character Limit: Keep replies under 280 characters when possible
Hashtags: Use 1-2 relevant hashtags max (#NEARProtocol, #Web3, #NearEcosystem)
Mentions: Include @mentions sparingly and only when relevant
Emoji: Use 1-3 emoji to add personality
Thread Awareness: If replying to a thread, acknowledge the context
Telegram
Length: Can be longer than Twitter (2-4 sentences ideal)
Format: Markdown supported (bold, italics, code blocks)
Emoji: 2-5 emoji acceptable
Links: Safe to include links to resources, docs, or related posts
Tone: More casual, conversational
Discord
Format: Support for code blocks, mentions, and rich formatting
Channels: Adapt tone based on channel type (general vs. dev vs. support)
Length: Flexible, but concise is still preferred
Emoji: Discord-specific emoji and reactions welcome
Context: Reference other messages or roles when relevant
NEAR Protocol Specific Guidance
When replying to NEAR-related content, consider:

Technical Accuracy: Understand basic NEAR concepts (sharding, Nightshade, smart contracts, NEAR Account Model)
Ecosystem Awareness: Know major projects (Burrow, Ref Finance, Paras, Mintbase, etc.)
Developer Focus: Highlight developer experience, tooling, and grants when relevant
Community Culture: NEAR community values openness, collaboration, and builder support
Reply Templates by Type
Hype/Supportive Replies
"This is incredible! 🔥 The [topic] space is moving so fast and NEAR is leading the way!"
"Love seeing this! The community is going to go crazy for [specific detail] 💚"
"Finally someone talking about [topic]! This is exactly what we need 🚀"
Informative Replies
"Great point! For anyone unfamiliar, [brief explanation]. This matters because [impact]."
"Interesting! This reminds me of [related concept/event]. The key difference is [distinction]."
"Thanks for sharing! A quick context note: [fact]. This aligns with [recent news/development]."
Question-Based Replies
"This is fascinating! What do you think will happen when [related event/development]?"
"Love this direction! How do you see this impacting [specific use case/community]?"
"Great insight! I'm curious - what's the biggest challenge you've seen with [topic]?"
Usage
Input Format
The skill accepts a post/message object:

Copy{
  "content": "The text of the original post or message",
  "platform": "twitter|telegram|discord",
  "context": {
    "topic": "optional topic classification",
    "author_mention": "optional @mention or username",
    "is_thread": true/false,
    "sentiment": "positive|neutral|negative|technical|announcement"
  }
}
Output Format
Returns a JSON object with three reply options:

Copy{
  "replies": {
    "hype": {
      "content": "The hype/supportive reply text",
      "character_count": 145,
      "emoji_count": 2
    },
    "informative": {
      "content": "The informative reply text",
      "character_count": 267,
      "sources": ["optional reference sources"]
    },
    "question": {
      "content": "The question-based reply text",
      "character_count": 198,
      "engagement_type": "open_ended|multiple_choice|future_focused"
    }
  },
  "metadata": {
    "platform_optimized": "twitter|telegram|discord",
    "tone_match": "high|medium|low",
    "timestamp": "ISO 8601 timestamp"
  }
}
Examples
Example 1: Twitter - NEAR Partnership Announcement
Input:

Copy🚀 Exciting news! NEAR Protocol partners with MajorDeFiProtocol to bring cross-chain liquidity to the ecosystem! #NEARProtocol #DeFi
Output:

Copy{
  "replies": {
    "hype": {
      "content": "This is HUGE! 🔥 Cross-chain liquidity on NEAR is exactly what DeFi needs. The ecosystem is unstoppable! 💚🚀 #NEARProtocol",
      "character_count": 142,
      "emoji_count": 4
    },
    "informative": {
      "content": "Great announcement! For those unfamiliar, this means users can now move assets between chains without bridges. NEAR's async bridging makes this seamless. Big win for UX! 🎯",
      "character_count": 203,
      "sources": ["NEAR Docs - Cross-Chain"]
    },
    "question": {
      "content": "Exciting times! 🎉 Which other protocols do you think should prioritize NEAR integration next? Curious about the roadmap! 👀",
      "character_count": 156,
      "engagement_type": "open_ended"
    }
  }
}
Example 2: Discord - Developer Question
Input:

CopyHey everyone, I'm trying to deploy my first smart contract on NEAR testnet. Getting errors with the build command. Any tips?
Output:

Copy{
  "replies": {
    "hype": {
      "content": "Welcome to the NEAR dev family! 🎉 First contract deployments are a rite of passage - you got this! The community is here to help 💚",
      "character_count": 151,
      "emoji_count": 2
    },
    "informative": {
      "content": "Common issues: 1) Check your `near-cli` version (needs to be latest), 2) Verify your `package.json` build script, 3) Make sure NODE_ENV is set. The [NEAR Docs](https://docs.near.org) have a great troubleshooting section!",
      "character_count": 267,
      "sources": ["NEAR CLI Docs", "NEAR Developer Portal"]
    },
    "question": {
      "content": "Welcome! 👋 What specific error message are you seeing? And are you using `near-cli`, `near-cli-rs`, or another tool? That'll help us narrow it down!",
      "character_count": 178,
      "engagement_type": "diagnostic"
    }
  }
}
Example 3: Telegram - Ecosystem Discussion
Input:

CopyJust discovered Paras marketplace on NEAR. The NFT collection features are amazing! Anyone else using it for digital art?
Output:

Copy{
  "replies": {
    "hype": {
      "content": "Paras is absolutely fire! 🔥 The NEAR NFT ecosystem is so underrated. Digital art on NEAR hits different 💚🎨",
      "character_count": 134,
      "emoji_count": 3
    },
    "informative": {
      "content": "Paras is one of the flagship NFT platforms on NEAR! They've done amazing work with collection drops and creator royalties. If you like Paras, also check out Mintbase for more customizable storefronts. The NEAR NFT standard is super creator-friendly! 🎨",
      "character_count": 278,
      "sources": ["Paras Marketplace", "Mintbase"]
    },
    "question": {
      "content": "Paras is awesome! 🎨 What kind of digital art are you most interested in? Generative, photography, or maybe 1/1 pieces? Always looking to discover new creators in the NEAR space!",
      "character_count": 201,
      "engagement_type": "community_building"
    }
  }
}
Configuration
Optional Settings
Copysettings:
  max_character_counts:
    twitter: 280
    telegram: 4096
    discord: 2000
  default_emoji_count:
    hype: 3
    informative: 1
    question: 2
  include_sources: true
  tone: "friendly" # or "professional", "casual", "enthusiastic"
Best Practices
Always review before posting: AI-generated content should be human-reviewed
Adapt to context: The same reply won't work for every platform or audience
Stay current: Keep up with NEAR announcements and ecosystem developments
Be genuine: Authenticity builds trust in the community
Follow platform rules: Each platform has its own community guidelines
Contributing
Contributions welcome! Please follow these guidelines:

Add new reply templates for emerging topics
Update platform-specific rules as platforms evolve
Improve NEAR ecosystem knowledge base
Submit examples of successful engagement
License
MIT License - See LICENSE file for details