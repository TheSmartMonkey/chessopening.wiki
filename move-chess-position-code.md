```javascript
function resetVariables() {
    board = null
    game = new Chess()
    $status = $('#status')
    $fen = $('#fen')
    $pgn = $('#pgn')
    moves = []
    currentMoveID = 0
}

$('#start').on("click", function () {
    const m = moves
    const id = currentMoveID
    resetVariables()

    moves = m
    currentMoveID = id
    board = Chessboard('board', config)
    updateStatus()
    clearMove()
});

$('#end').on("click", function () {
    const m = moves
    const id = currentMoveID
    resetVariables()

    moves = m
    currentMoveID = id
    config.position = m[currentMoveID].fen
    game.load(config.position)
    board = Chessboard('board', config)

    updateStatus()
    clearMove()
    addAllMoves(moves)
});

$('#back').on("click", function () {
    // Store moves
    const m = moves
    const id = currentMoveID
    resetVariables()

    if (id < 1) {
        currentMoveID = id
        config.position = 'start'
    } else {
        currentMoveID = id - 1
        config.position = m[currentMoveID].fen
    }

    moves = m
    game.load(config.position)
    board = Chessboard('board', config)
    updateStatus()
    clearMove()
    addAllMoves(moves)
});

$('#next').on("click", function () {
    // Store moves
    const m = moves
    const id = currentMoveID
    resetVariables()

    if (m.length != 0) {
        if (id + 1 > m.length - 1) {
            currentMoveID = id
        } else {
            currentMoveID = id + 1
        }
        moves = m
        config.position = m[currentMoveID].fen
        game.load(config.position)
        board = Chessboard('board', config)
    } else {
        currentMoveID = -1
    }

    updateStatus()
    clearMove()
    addAllMoves(moves)
});
```

```html
<!-- Move buttons -->
<div class="buttons">
  <button id="start" class="btn-icon btn-sep">
	<img src="assets/rewind.png" alt="start" width="32" height="32">
  </button>
  <button id="back" class="btn-icon btn-sep">
	<img src="assets/back.png" alt="back" width="32" height="32">
  </button>
  <button id="next" class="btn-icon btn-sep">
	<img src="assets/next.png" alt="next" width="32" height="32">
  </button>
  <button id="end" class="btn-icon">
	<img src="assets/fast-forward.png" alt="end" width="32" height="32">
  </button>
</div>
```