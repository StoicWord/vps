Triton 4.2.0-carbon-preview2 — experimental rebuild

Contents: separate Spigot and Velocity jars, complete modified source ZIP,
installation documentation inside source/Triton-4/docs/AUTOMATIC-TRANSLATION.md
(after extracting Triton-SOURCE.zip), and SHA-256 checksums.

Spigot: Minecraft 1.8.8 target, Java 21+, compiled against the supplied ProtocolLib
5.4.0-Carbon-ThreadSafe.jar. Install ProtocolLib separately. Use only the Spigot
Triton jar in that server's plugins folder.
Velocity: use Java 25 and the Velocity Triton jar on the proxy. Do not install
the Spigot PacketEvents jar on Velocity. Both packages remain untested on a live server.

Automatic translation requires an HTTPS LibreTranslate provider endpoint and,
if required by that provider, TRITON_TRANSLATION_KEY. It is disabled by default.
Cold text stays original until a later display can use a cached translation.
Guild/rank names and offline names unknown to the plugin need protected terms.
No all-language catalogue, completed Carbon API integration, Java 11 support,
1.8.8 scoreboard translation or zero-lag guarantee is claimed.

Built from clean outputs on JDK25 with Gradle9.8.1. Repository tests:
126 passed, 1 skipped; no failures. Separate cache/protection and component
checks passed. These do not establish live Minecraft/Velocity compatibility.
