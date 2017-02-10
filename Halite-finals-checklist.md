As little manual code or database manipulation should be done as possible. Best case is that all steps in the checklist are accomplished by configuration settings or running a script.

1. Close submissions.
2. Stop game tasks being handed out.
3. Wait for all compilation and game tasks to complete.
     * Game tasks could be killed, but compile tasks should be allowed to complete
4. Reset player mu, sigma and games played.
     * It would be really nice if this was done by creating a new fake upload.
     * This would keep the final open contest ranks as the previous version.
     * The previous fully compiled bot should be kept as the new version of course.
     * Essentially the equivalent of the two queries at lines 138 and 134 of ManagerAPI.php
     * Q: Is there anything version number specific in the worker bot download code path?
5. Change seeding method to choose the player ordered by the least number of games played.
     * This is most similiar to the 'least recent' seeding during the open contest but 'least recent' can still lead to game imbalances.
6. Enable game tasks again.
7. Yay, the finals are running.