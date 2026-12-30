# Telegram Resource Search Skill

## Goal
When the user asks to search for Telegram channels, groups, bots, resources, or historical messages, automatically query the following 10 public index sites, deduplicate results, filter for relevance, and verify that public links are valid. Output a clean Markdown table with columns: Name | Description | Type | Source | Link | Notes. Mark any unverified links clearly as "未验证". Never invent results.

## Available Search Sites (grouped by priority and purpose)

### Group 1: Global Resource Search
1. **Telegago**  
   URL: https://cse.google.com/cse?cx=006368593537057042503:efxu7xprihg  
   Purpose: Google Custom Search scoped to public Telegram content (channels, groups, messages, Telegraph). Supports advanced Google operators. No login required.

2. **Lyzem**  
   URL: https://lyzem.com/  
   Purpose: Search public channels, groups, posts, bots and Telegraph pages. Excellent for discovering niche and less visible resources. No login required.

3. **TGFind**  
   URL: https://tgfind.io/ (or https://tgfind.org)  
   Purpose: Keyword + time-range search for historical messages. Also useful for channel/group/bot discovery and analytics.

### Group 2: Channel Discovery & Verification
4. **TGStat**  
   URL: https://tgstat.com/ or https://tgstat.ru/  
   Purpose: Channel and group statistics, subscriber counts, average reach, historical posts, citation index. Best for verifying whether a channel is actually active.

5. **Telemetr**  
   URL: https://telemetr.me/ or https://telemetr.io/  
   Purpose: Track popular channels, subscriber growth curves, and advertising history. Useful for spotting real vs. inflated growth.

6. **Teleteg**  
   URL: https://teleteg.com/  
   Purpose: Multi-condition filtering (language, member count, activity, location, etc.) for overseas vertical communities and groups.

7. **Tlgrm**  
   URL: https://tlgrm.eu/channels  
   Purpose: English / overseas information and technology channel directory with clear categories.

### Group 3: Chinese Resource Navigation
8. **名刀电报搜索**  
   Purpose: Long-standing Chinese search entry (often powered by Google CSE). Good for finding Chinese resources and interest groups.  
   Common entry: https://xtea.io/ts.html (or related CSE links)

9. **Telegram 公众索引系统**  
   Purpose: Chinese-friendly public index covering channels, groups, bots, stickers and themes. Strong support for Traditional Chinese content.

10. **JPSY 精品索引**  
    URL: https://www.jpsy.org/  
    Purpose: Resource search + Bot + Mini App navigation. Supports web / Mini App / Bot, updated in near real-time.

## Execution Workflow (must follow strictly)
1. Parse the user's request → extract keywords, preferred language, type (channel / group / bot / resource), and optional time range.
2. Select and query relevant sites in parallel (Chinese queries prioritise Group 3 + Lyzem/Telegago; overseas queries prioritise Teleteg/Tlgrm/TGStat).
3. After collecting results:
   - Deduplicate by username or t.me link
   - Prefer results that show recent activity when stats are available
   - Verify that public links resolve to a valid t.me page
4. Output format (Markdown table):

   | 名称 | 简介 | 类型 | 来源站点 | 链接 | 备注（活跃度/订阅数/验证状态） |

5. Safety rules:
   - Process only public content
   - Never download or execute unknown files
   - Clearly label unverified links as "未验证"
   - Do not fabricate any results

## Example Usage
User: 「找关于 AI 绘画的中文 Telegram 频道」
Agent: Query 名刀, JPSY, Lyzem, Telegago, TGStat etc. → deduplicate → return the table.

Once configured, the user only needs to say “用 Telegram Skill 搜 xxx” and the agent handles the rest.
