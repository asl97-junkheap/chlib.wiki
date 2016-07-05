# Bug Fixes
##### High CPU usage when bot in high amount of room
* Fixes:
    * [Threads Removal](#threads-removal)

    * [Event base send and recv](#event-base-send-and-recv)

    * [Fix possible dead thread on ungraceful disconnects](#fix-possible-dead-thread-on-ungraceful-disconnects)
* Cause: Thread thrashing and busy select
* Special Thanks to [@donboricua](https://github.com/donboricua) for providing his bot for live testing.

# Changes/Fixes
##### Threads removal
* Patch: [4312c988](https://github.com/asl97-junkheap/chlib/commit/4312c988498b181016b913d2680027980c41ba1b)
* Reason: Fix thread thrashing 
* Side effect: allow processing multiple `blocking` message in a room

    long `blocking` function no longer stop ping from getting send
* Warning: having too many `blocking` message can 'freeze' the bot from reading new message and event.

    it shouldn't cause disconnection though and bots should be coded to process message in a `non-blocking` way

    **upstream note**: `blocking` message affect per room and long `blocking` can disconnect bot

* Note: letting a single thread handle ping, read and write reduce thread swapping and cpu problem related to it

    `os.getloadavg()` was returning values around 14 before the thread removal patch

###### Event base send and recv:
* Patch: [4312c988](https://github.com/asl97-junkheap/chlib/commit/4312c988498b181016b913d2680027980c41ba1b)
* Points: [Line 46](https://github.com/asl97-junkheap/chlib/commit/4312c988498b181016b913d2680027980c41ba1b#diff-816c1825f8a7ce29893d0c5f630a7176R46) and [Line 58](https://github.com/asl97-junkheap/chlib/commit/4312c988498b181016b913d2680027980c41ba1b#diff-816c1825f8a7ce29893d0c5f630a7176R58)
* Reason: Fix high CPU usage cause by 'polling' select
* Upstream:
    * Cause: [upstream line 184](https://github.com/cellsheet/chlib/blob/64b7f84c9b7c3a6bc013b9a6d78b6a5f90d58592/chlib.py#L184)
    * Note: select doesn't block due to the wlist

        this result in a polling select which is call once per 0.1 second
* Side effect: Reduce receive and respond lag

##### Fix possible dead thread on ungraceful disconnects
* Patch: [18d48e0f](https://github.com/asl97-junkheap/chlib/commit/18d48e0f0ac944f4658acb401732efebd6a3eb42)
* Point: [Line 53](https://github.com/asl97-junkheap/chlib/commit/18d48e0f0ac944f4658acb401732efebd6a3eb42#diff-816c1825f8a7ce29893d0c5f630a7176R53)
* Reason: Fix CPU usage cause by dead connection
* Upstream
    * cause: [line 198](https://github.com/cellsheet/chlib/blob/64b7f84c9b7c3a6bc013b9a6d78b6a5f90d58592/chlib.py#L198)
    * issue: [25](https://github.com/cellsheet/chlib/issues/25)
    * note: this cause dead busy loop thread

##### Named timer thread
* Patch: [b2ad4b41](https://github.com/asl97-junkheap/chlib/commit/b2ad4b41e9a9716e7273772d7605713e08726985)
* Point: [Line 101](https://github.com/asl97-junkheap/chlib/commit/b2ad4b41e9a9716e7273772d7605713e08726985#diff-495c54c33f738167717768f67779c45eR101)
* Reason: Unnamed thread are annoying to debug
* Upstream
    * pull request: [42](https://github.com/cellsheet/chlib/pull/42)

# Unmerged/Testing
##### Fix high CPU usage cause by busy select
* Patch: [50a07794](https://github.com/asl97-junkheap/chlib/commit/50a077941fa88793d7ae0e93e589bc7f766aa56b)
* Note: select return as soon as there is data to process causing select get call multiple time.

    the fix delay the select call and that result lesser amount of call and bigger batches of data

    resulting in lower cpu usage.