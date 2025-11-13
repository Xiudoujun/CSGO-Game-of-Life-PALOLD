=== RUN   TestKeyboard
=== RUN   TestKeyboard/p
    util_test.go:409: Testing for first StateChange Executing event
    util_test.go:278: [Event] Completed Turns 0        Executing
    util_test.go:460: Testing for StateChange Paused event
    util_test.go:275: [Event] Completed Turns 20       Final Turn Complete
    keyboard_test.go:45: ERROR Your program has returned from the gol.Run function before it was unpaused
    util_test.go:278: [Event] Completed Turns 20       Quitting
    util_test.go:637: ERROR No StateChange Paused events received in 2 seconds
    util_test.go:438: Testing for StateChange Executing event
    util_test.go:637: ERROR No StateChange Executing events received in 2 seconds
=== RUN   TestKeyboard/s
    util_test.go:409: Testing for first StateChange Executing event
    util_test.go:278: [Event] Completed Turns 0        Executing
    util_test.go:568: Testing image output
    util_test.go:265: [Event] Completed Turns 1349     Alive Cells 6599     Avg  665 turns/sec
    util_test.go:265: [Event] Completed Turns 2710     Alive Cells 5932     Avg  673 turns/sec
    util_test.go:637: ERROR No ImageOutput events received in 4 seconds
                        If tests are running in WSL2, please make sure project is located within WSL2 file system rather than Windows!
                        i.e. Your path must not start with /mnt/...
    util_test.go:652: WARN Your program has not returned from the gol.Run function
                                                Continuing with other tests, leaving your program executing
                                                You may get unexpected behaviour
=== RUN   TestKeyboard/q
    util_test.go:409: Testing for first StateChange Executing event
    util_test.go:278: [Event] Completed Turns 0        Executing
    util_test.go:568: Testing image output
    util_test.go:265: [Event] Completed Turns 1140     Alive Cells 6845     Avg  559 turns/sec
    util_test.go:265: [Event] Completed Turns 2253     Alive Cells 6708     Avg  558 turns/sec
    util_test.go:637: ERROR No ImageOutput events received in 4 seconds
                        If tests are running in WSL2, please make sure project is located within WSL2 file system rather than Windows!
                        i.e. Your path must not start with /mnt/...
    util_test.go:524: Testing for StateChange Quitting event
    util_test.go:265: [Event] Completed Turns 3340     Alive Cells 6184     Avg  553 turns/sec
    util_test.go:637: ERROR No StateChange Quitting events received in 2 seconds
    util_test.go:637: ERROR Your program has not returned from the gol.Run function
                                                Continuing with other tests, leaving your program executing
                                                You may get unexpected behaviour
=== RUN   TestKeyboard/p+s
    util_test.go:409: Testing for first StateChange Executing event
    util_test.go:278: [Event] Completed Turns 0        Executing
    util_test.go:460: Testing for StateChange Paused event
    util_test.go:265: [Event] Completed Turns 643      Alive Cells 6469     Avg  313 turns/sec
    util_test.go:637: ERROR No StateChange Paused events received in 2 seconds
    util_test.go:568: Testing image output
    util_test.go:265: [Event] Completed Turns 1299     Alive Cells 6821     Avg  320 turns/sec
    util_test.go:265: [Event] Completed Turns 1954     Alive Cells 6686     Avg  323 turns/sec
    util_test.go:637: ERROR No ImageOutput events received in 4 seconds
                        If tests are running in WSL2, please make sure project is located within WSL2 file system rather than Windows!
                        i.e. Your path must not start with /mnt/...
    util_test.go:652: WARN Your program has not returned from the gol.Run function
                                                Continuing with other tests, leaving your program executing
                                                You may get unexpected behaviour
=== RUN   TestKeyboard/p+q
    util_test.go:409: Testing for first StateChange Executing event
    util_test.go:278: [Event] Completed Turns 0        Executing
    util_test.go:460: Testing for StateChange Paused event
    util_test.go:265: [Event] Completed Turns 556      Alive Cells 6691     Avg  270 turns/sec
    util_test.go:637: ERROR No StateChange Paused events received in 2 seconds
    util_test.go:568: Testing image output
    util_test.go:265: [Event] Completed Turns 1110     Alive Cells 6776     Avg  273 turns/sec
    util_test.go:265: [Event] Completed Turns 1678     Alive Cells 6428     Avg  277 turns/sec
    util_test.go:637: ERROR No ImageOutput events received in 4 seconds
                        If tests are running in WSL2, please make sure project is located within WSL2 file system rather than Windows!
                        i.e. Your path must not start with /mnt/...
    util_test.go:524: Testing for StateChange Quitting event
    util_test.go:265: [Event] Completed Turns 2230     Alive Cells 6650     Avg  279 turns/sec
    util_test.go:637: ERROR No StateChange Quitting events received in 2 seconds
    util_test.go:637: ERROR Your program has not returned from the gol.Run function
                                                Continuing with other tests, leaving your program executing
                                                You may get unexpected behaviour
--- FAIL: TestKeyboard (43.23s)
    --- FAIL: TestKeyboard/p (9.03s)
    --- FAIL: TestKeyboard/s (6.53s)
    --- FAIL: TestKeyboard/q (8.54s)
    --- FAIL: TestKeyboard/p+s (8.56s)
    --- FAIL: TestKeyboard/p+q (10.56s)
