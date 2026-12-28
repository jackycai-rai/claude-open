# claude-open

A one-page forwarder. Some apps only make `https` links clickable, so this page takes one and opens the Claude desktop app through `claude://`.

    https://jackycai-rai.github.io/claude-open/#chan_<project id>/cmsg_<thread id>

Leave out `/cmsg_…` to open the project itself. Only ids in this form are accepted. The page stores and sends nothing; the part after `#` never reaches the server.
