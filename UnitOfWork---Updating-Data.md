If you want to make updates, creates or deletes to any data that is powered via EntityFramework then you need to use the UnitOfWork Manager and follow our convention outlined below.

UnitOfWorkManager shown below is a property on our 'BaseController' which you should inherit from on all your controllers.

    using (var unitOfWork = UnitOfWorkManager.NewUnitOfWork())
    {
        try
        {
            // Do all logic here
    
            // Commit the transaction
            unitOfWork.Commit();
        }
        catch (Exception ex)
        {
            // Roll back database changes 
            unitOfWork.Rollback();
            // Log the error
            LogError(ex);

            // Do what you want
        }
    }

