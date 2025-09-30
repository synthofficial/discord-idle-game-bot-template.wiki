# Creating a Slash Command

The slash command is strongly typed, and is formatted as below.

```js
import { ChatInputCommandInteraction, SlashCommandBuilder } from "discord.js";
import { SlashCommand } from "../types";


export default {
    command: new SlashCommandBuilder()
        .setName("ping")
        .setDescription("Returns the API latency."),
    execute: async(interaction : ChatInputCommandInteraction) => {
        await interaction.reply(`Pong!\n${interaction.client.ws.ping}ms!`);
    }
} as SlashCommand;
```

To import prisma in a slash command, you can import it.
```ts
import { prisma } from "../Client/database";
```