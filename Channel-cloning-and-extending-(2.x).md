> Written by Eana Hufwe for v2.0.0

By cloning an existing slave channel, you can ~~manage multiple accounts from the same IM platform using the same master channel~~. This is done by extending the channel class and overriding the channel ID, you can also modify a channel locally in this way.

> Note: To have multiple accounts with the same channel, use "Instance ID". 

It should work for most channels, but it depends on channels' implementation.

## Example
This example is simplified for just cloning a channel with minimum modifications. If you want to make further changes, please refer to the documentation for details.

1. Look for the channel class you want to clone, and note down it's _full qualified name_, that is a name that you can import with. In this example, `efb_dummy_slave.DummyChannel` will be used.
1. Navigate to the modules path, or `EFB_DATA_PATH/modules`, defaulted to `~/.ehforwarderbot/modules`.
1. Create a file `dummy_clone.py`, and include the following code:
   ```python
   from efb_dummy_slave import DummyChannel

   class DummyCloneChannel(DummyChannel):
       channel_id = "dummy_clone.DummyCloneChannel"  
       # This is usually the file name and the class name of the clone
       channel_name = "Dummy clone channel"
       channel_emoji = "💭"
   ```
1. Configure the channel as instructed by the channel author, but with the new channel ID (`dummy_clone.DummyCloneChannel`).
1. Enable the channel in your `config.yaml` with the new ID.
   
## Technical details
EFB adds `EFB_DATA_PATH/modules` to its `PYTHON_PATHS` before it runs, and try to use the registered name as a fully qualifying path to import the class.