
## Some quality of life settings
### Disable sleep
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target

### Re-enable sleep
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target
