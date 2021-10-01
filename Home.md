Welcome to the dataretriever wiki!

# Example usage

We have following consumption data in the database:
* DataEntry
  *   DataItemId
  *   BeginDate
  *   EndDate
  *   Value

And repository with basic data retrieving functions

    ` 
    public class DataEntryRepository : GenericRepository<DataEntry>, IDataEntryRepository
    {
        public DataEntryRepository(Data.ContextManager contextManager) : base(contextManager)
        { }

        /// <summary>
        /// Summary between begin and end dates
        /// </summary>
        /// <param name="begin"></param>
        /// <param name="end"></param>
        /// <returns></returns>
        public DataEntrySummary GetSummaryBetween(int itemId, DateTime begin, DateTime end)
        {
 
            var query = _contextManager.GetQueryable<DataEntry>();

            var summary = query.Where(x => x.DataItemId == itemId && x.BeginDate >= begin && x.EndDate <= end)
                        .GroupBy(x => x.DataItemId)
                        .Select(entry => new DataEntrySummary
                        {
                            ItemId = entry.Key,
                            BeginDate = entry.Min(x => x.BeginDate),
                            EndDate = entry.Max(x => x.EndDate),
                            Value = entry.Sum(x => x.Value)
                        });

            return summary.FirstOrDefault();
        }

        /// <summary>
        /// Get data entries which overlaps with given dates
        /// </summary>
        /// <param name="begin"></param>
        /// <param name="end"></param>
        /// <returns></returns>
        public IEnumerable<DataEntrySummary> GetOverlapping(int itemId, DateTime begin, DateTime end)
        {
            var query = _contextManager.GetQueryable<DataEntry>();

            var summary = query.Where(x => x.DataItemId == itemId &&
                (
                    (x.BeginDate <= begin && x.EndDate > end)
                    || (x.BeginDate <= begin && x.EndDate > begin && x.EndDate < end)
                    || (x.BeginDate >= begin && x.BeginDate < end && x.EndDate > end)
                ))
                .Select(entry => new DataEntrySummary
                {
                    ItemId = entry.DataItemId,
                    BeginDate = entry.BeginDate,
                    EndDate = entry.EndDate,
                    Value = entry.Value
                });
            
            return summary.ToList();
        }

    }
    `

We will need helper class which implements **DataRetrieve.IDataRepository** and handles DataEntry.DataItemId

    `
    public class DataRetrieveHelper : DataRetrieve.IDataRepository
    {
        private IDataEntryRepository _repo;

        public int ItemId { get; set; }

        public DataRetrieveHelper(IDataEntryRepository repoDataEntry)
        {
            this._repo = repoDataEntry;
        }

        public IEnumerable<DataValueItem> GetOverlapping(DateTime begin, DateTime end)
        {
            if (this.ItemId <= 0) { throw new ArgumentException($"ItemId is missing: {this.ItemId}"); }

            var data = this._repo.GetOverlapping(this.ItemId, begin, end);

            return data.Select(x => new DataValueItem()
            {
                BeginDate = x.BeginDate,
                EndDate = x.EndDate,
                Value = x.Value
            });
        }

        public DataValueItem GetSummaryBetween(DateTime begin, DateTime end)
        {
            if (this.ItemId <= 0) { throw new ArgumentException($"ItemId is missing: {this.ItemId}"); }

            var data = this._repo.GetSummaryBetween(this.ItemId, begin, end);

            if (data == null) { return null; }

            return new DataValueItem()
            {
                BeginDate = data.BeginDate,
                EndDate = data.EndDate,
                Value = data.Value
            };
        }
    }
    `

Using DataRetrieve with DataRetrieveHelper

    `
            var retriever = new DataRetrieve.DataRetriever();
            var helper = new DataRetrieveHelper(new DataEntryRepository(context)) { 
                ItemId = itemId
            };
            
            var retrieveParams = new RetrieveParams();
            // one year with two months intervals
            parameters.BeginDate = new DateTime(2020, 1, 1);
            parameters.EndDate = new DateTime(2021, 1, 1);
            parameters.IntervalFullMonths = 2;

            var dataToBeReturned = retriever.RetrieveData(helper, parameters);
    `
