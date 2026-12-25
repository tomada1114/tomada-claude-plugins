# Talking to Muse on muse.ai

Use the tool that drives tomada's real Chrome, where muse.ai is already signed in: Claude in Chrome from Claude Code (load `operating-chrome` first), the Chrome plugin from Codex. An in-app or headless browser has no sign-in. If muse.ai asks for a sign-in, stop and ask tomada to handle it.

Tool names below are Claude in Chrome's. From Codex, use the matching operation: find an element by its accessible name, run JavaScript in the page, take a screenshot. If page JavaScript is not available, fill the message box in one operation; never type the message key by key, because Enter sends it half-written.

## The screen

- Left sidebar: **メインチャット**, then **サイドチャット** with a **+** button (`find` "新しいサイドチャット") and the side chats, pinned ones first. Each side chat is a thread at `/thread/<uuid>`; do not keep the uuids, find the chat by name.
- Hovering a side chat shows a small **その他のスレッドアクション** button: ピン留め, 名前を変更, アーカイブ, 削除. Never click 削除. The button is not there to press until the pointer is on the chat's row: `hover` the row first.
- The screen's labels are Japanese or English depending on the session. When `find` returns nothing for a Japanese name, use the English one: 新しいサイドチャット is **New side chat**, その他のスレッドアクション is **More thread actions**, 名前を変更 is **Rename**.
- Right panel: Muse's status under its name, the scheduled tasks (cron), and a log of today's tasks. The status reads **リンク済み** when idle; anything else (回答中, 確認中, ツールを読み込み中, チャットを一覧表示中 and others) means Muse is working on some chat.
- Requests go to the side chat 「Claude Code requests」. Never type into the main chat or any other side chat. Muse is one agent shared by every chat, so in 「Claude Code requests」 send only while it is idle and read only what follows your own message.
- Other sessions may be driving Chrome at the same moment. Work only in the tab you opened, and press a button that has a name by that name (`find`, then click the ref), not by a position on a screenshot: a click by position that lands beside the button changes the page for everyone (it has collapsed the sidebar). The send button has no name; take a fresh screenshot of your own tab right before clicking it.

## Open the window

1. `navigate` to `https://muse.ai/`.
2. Click the side chat **Claude Code requests** in the left sidebar (find it by name). Check Muse is idle (リンク済み) before sending, and read your reply after your message only. If the chat is missing, stop and ask tomada instead of creating one or using the main chat.

## Send

- The message box is a `textarea` (placeholder メッセージ). Insert the whole Markdown message in one `javascript_tool` call so line breaks go in without sending:

  ```js
  const ta = document.querySelector('textarea');
  const setter = Object.getOwnPropertyDescriptor(HTMLTextAreaElement.prototype, 'value').set;
  setter.call(ta, message);
  ta.dispatchEvent(new Event('input', { bubbles: true }));
  ta.focus();
  ```

- Screenshot the box, then click the send button (the round button at the right end of the box; it has no accessible name, so `find` does not return it). Check the box is empty afterwards (`document.querySelector('textarea').value.length === 0`).

## Wait for the reply

- Muse takes seconds to a few minutes. Poll every 15–30 seconds with `javascript_tool`, reading the text after your message and the status under **Muse** in the right panel; the reply is complete when the status is back to リンク済み and the reply text is the same on two polls in a row. Another chat's work (tomada's own chats, a cron) also changes the status, so read the reply itself too.
- Read the reply by slicing `document.body.innerText` from the last occurrence of a phrase unique to the end of your message. Long replies are cut off in the tool output, so read them in pieces, starting each slice at a heading from the previous one.
- Replies can end with choice buttons (a widget). Those are tomada's decisions: bring them back to the chat instead of clicking one.

## Close

Close the tab you opened (`tabs_close_mcp`) when the request is finished.
