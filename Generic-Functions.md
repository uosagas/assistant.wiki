## Pause example
Pauses the script routine

```lua
-- Function to wait for a specified amount of seconds
function wait(seconds)
    local start = os.time()
    repeat until os.time() > start + seconds
end


-- While loop that repeats every 3 seconds
while true do
    myTargetSerial = 1076882031
    Messages.Overhead('UGH THAT HURTS', myTargetSerial)
    Player.UseObject(myTargetSerial)
    wait(3) -- <-- Here function 'wait' is used
end
``` 


