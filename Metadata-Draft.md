`-- Database Setup`
`CARDS {`
    `CARD_ID: number, // partition key`
    `AGE: number, // [1, 2, 3]`
    `NAME: string,`
    `CATEGORY: string, // ["BROWN", "GRAY", "BLUE", "GREEN", "RED", "YELLOW", "PURPLE"]`
    `VALUE: Array,`
    `VALUE_TYPE: string, // ["AND", "OR", "DISCOUNT", "CONDITION"]`
    `RESOURCE_COST: Array, // [Q,["WOOD", "ORE", "STONE", "CLAY", "GLASS", "LOOM", "PAPYRUS", "COMPASS", "TABLET", "GEAR", "POINT", "SHIELD", "COIN"]]`
    `CHAIN_COST: Array, // card_id`
    `CHAINS: Array,`
    `IMAGE_URL: string,`
    `NUM_PLAYERS: number,`
`} `

    `VALUE_TYPE = AND / OR`
      `VALUE:`
      `[`
        `[Q, R],`
        `[Q, R]`
      `]`
    `VALUE_TYPE = DISCOUNT`
      `VALUE:`
      `[`
        `["WOOD", "ORE", "CLAY", "STONE", "GLASS", "PAPYRUS", "LOOM"],`
        `["LEFT","RIGHT", "SELF"]`
      `]`

    `VALUE_TYPE = CONDITION`
      `VALUE:`
      `[`
        `["BROWN", "GRAY", "BLUE", "GREEN", "RED", "YELLOW", "PURPLE", "STAGE", "MILITARY_LOSS"],`
        `["LEFT", "RIGHT", "SELF"]`
        `[`
          `[Q, R],`
          `[Q, R]`
        `]`
      `]`

`BOARDS (`
    `BOARD_ID: number,  // Partition key`
    `NAME: string,`
    `SIDE: string, // ["A", "B"]`
    `RESOURCE: string, // ["WOOD", "ORE", "STONE", "CLAY", "GLASS", "LOOM", "PAPYRUS", "COMPASS"]`
    `S1_COST: array, // [Q,["WOOD", "ORE", "STONE", "CLAY", "GLASS", "LOOM", "PAPYRUS", "COMPASS", "TABLET", "GEAR", "POINT", "SHIELD", "COIN"]]`
    `S2_COST: array,`
    `S3_COST: array,`
    `S1_VALUE: array,`
    `S2_VALUE: array,`
    `S3_VALUE: array`
`)`

`-- SERVER`

`GAME {`
    `GAME_ID`
    `TURN`
    `PLAYERS {`
        `ID`
        `NAME`
        `CARDS: [] // CARD_IDS`
    `}`
    `CARD_HANDS {`
      `HAND_ID:`
    `}`
`}`

`PLAYERS {`

`}`


`-- CLIENT`

`PLAYER: {`
  `GAME_STATS:`
  `MILITARY: {`
      `LOSS: number,`
      `ONE: number,`
      `THREE: number,`
      `FIVE: number`
  `}`
  `CURRENT_HAND: []`
  `...`
  `CARDS: {`
    `BROWN: [],`
    `GRAY: [],`
    `BLUE: [],`
    `GREEN: [],`
    `RED: [],`
    `YELLOW: [],`
    `PURPLE: [],`
  `},`
  `BOARD: {`
    `ID: number,`
    `NAME:`
    `SIDE: // [A,B]`
    `S1_COST`
    `S1_VALUE`
    `S1_BUILT?`
    `S2_COST`
    `S2_VALUE`
    `S2_BUILT?`
    `S3_COST`
    `S3_VALUE`
    `S3_BUILT?`
  `}`
  `RESOURCES: { // Sellable`
    `COIN: number,`
    `POINT: number,`
    `SHIELD: number,`
    `WOOD: number,`
    `ORE: number,`
    `STONE: number,`
    `CLAY: number,`
    `GLASS: number,`
    `PAPYRUS: number,`
    `LOOM: number,`
    `COMPASS: number,`
    `TABLET: number,`
    `GEAR: number,`
  `}`
  `OPTIONAL_RESOURCES: [ // Sellable - Brown/Gray - Optional`
    `[[Q, R], [Q, R]],`
    `[[Q, R], [Q, R], [Q, R]]`
  `]`
  `PERSONAL_RESOURCES: [ // Board/Purple/Yellow/Stage/etc.`
    `[[Q,R]],`
    `[[Q, R], [Q, R]],`
    `[[Q, R], [Q, R], [Q, R]]`
  `]`
`}`
